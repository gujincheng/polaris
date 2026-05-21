# 华为 OBS S3 兼容性修复记录

## 背景

在使用 Apache Polaris 连接华为云 OBS（对象存储服务）创建 Iceberg 表时，遇到以下错误：

```
x-amz-content-sha256 header does not match what was computed
```

该错误仅在 OBS 上出现，MinIO 和 SeaweedFS 不受影响。

## 根因分析

AWS SDK v2 在上传文件时默认使用 chunked signing 模式（`STREAMING-AWS4-HRSA-SHA256-PAYLOAD`），在 `x-amz-content-sha256` 请求头中发送 chunked signing 标记而非实际的 SHA256 哈希值。华为 OBS 严格校验该请求头，与实际计算的哈希值不一致时返回签名错误。

MinIO 和 SeaweedFS 不严格校验 `x-amz-content-sha256`，因此不会出现此问题。

## 修复方案

通过 `S3Configuration.chunkedEncodingEnabled(false)` 禁用 chunked encoding，使 AWS SDK 计算并发送实际的 SHA256 哈希值，而非 chunked signing 标记。

## 涉及文件及变更说明

### 1. 新增文件：PolarisS3ClientFactory.java

**路径**: `runtime/service/src/main/java/org/apache/polaris/service/catalog/io/PolarisS3ClientFactory.java`

自定义的 `S3FileIOAwsClientFactory` 实现，核心逻辑：
- 实现 Iceberg 的 `S3FileIOAwsClientFactory` 接口
- `buildS3Configuration()` 方法中设置 `chunkedEncodingEnabled(false)` 禁用 chunked encoding
- 保留 Iceberg 原生 `S3FileIOProperties` 的其他配置（pathStyleAccess、useArnRegion、accelerateMode 等）
- `s3()` 方法中用自定义 `buildS3Configuration()` 替代 `s3FileIOProperties::applyServiceConfigurations`
- `s3Async()` 方法保持与 Iceberg 原生一致的构建逻辑

### 2. 修改文件：AwsCredentialsStorageIntegration.java

**路径**: `polaris-core/src/main/java/org/apache/polaris/core/storage/aws/AwsCredentialsStorageIntegration.java`

变更内容：
- 在 `getSubscopedCreds()` 方法中，当 `stsUnavailable: true`（即不使用 AWS STS AssumeRole）时，将 `s3.client-factory-impl` 属性注入 `StorageAccessConfig`
- **关键细节**：该属性放入 `internalProperties`（而非 `extraProperties`），确保仅在 Polaris 服务端使用，不会通过 Iceberg REST 协议泄露给 Spark 客户端

```java
if (!shouldUseSts(storageConfig)) {
  accessConfig.putInternalProperty(
      "s3.client-factory-impl",
      "org.apache.polaris.service.catalog.io.PolarisS3ClientFactory");
}
```

### 3. 原理：internalProperties vs extraProperties 的区别

| 属性类型 | 服务端（Polaris） | 客户端（Spark） |
|---------|-----------------|---------------|
| `credentials()` | `DefaultFileIOFactory` 合入 FileIO 属性 | 通过 REST 响应发送 |
| `extraProperties()` | `DefaultFileIOFactory` 合入 FileIO 属性 | 通过 REST 响应 `config` 字段发送 |
| `internalProperties()` | `DefaultFileIOFactory` 合入 FileIO 属性 | **不发送**（仅服务端可见） |

- `DefaultFileIOFactory.loadFileIO()` 同时合并 `credentials()`、`extraProperties()` 和 `internalProperties()` 到 S3FileIO 属性中，因此 Polaris 服务端能正确使用 `PolarisS3ClientFactory`
- `IcebergCatalogHandler.buildLoadTableResponseWithDelegationCredentials()` 只将 `extraProperties()` 添加到 REST 响应的 `config` 字段，`internalProperties()` 不会被发送给客户端
- 因此 Spark 客户端不会尝试加载 `PolarisS3ClientFactory`（该类不在客户端 classpath 中），避免了 `ClassNotFoundException`

## 遇到的问题及解决过程

### 问题1：ClassNotFoundException

**现象**: Spark 客户端报错 `ClassNotFoundException: org.apache.polaris.service.catalog.io.PolarisS3ClientFactory`

**原因**: 初版将 `s3.client-factory-impl` 放入 `extraProperties`，该属性通过 `LoadTableResponse.config` 传递给 Spark 客户端，但客户端 classpath 中没有 `PolarisS3ClientFactory` 类

**解决**: 将 `s3.client-factory-impl` 从 `putExtraProperty` 改为 `putInternalProperty`，使其仅在 Polaris 服务端可见

### 问题2：S3AsyncClient 构建编译错误

**现象**: `HttpClientProperties.applyHttpClientConfigurations` 类型不匹配，无法应用于 `S3AsyncClient.builder()`

**原因**: `applyHttpClientConfigurations` 方法签名要求 `AwsSyncClientBuilder`，而 `S3AsyncClient.builder()` 返回 `S3AsyncClientBuilder`

**解决**: 在 `s3Async()` 的非 CRT 路径中移除 `httpClientProperties::applyHttpClientConfigurations` 调用

## 配置要求

使用华为 OBS 或其他不支持 AWS STS 的 S3 兼容存储时，需要在 Polaris 的存储配置中设置 `stsUnavailable: true`，例如：

```json
{
  "storageConfigInfo": {
    "storageType": "S3",
    "stsUnavailable": true,
    "endpointUri": "https://obs.cn-north-4.myhuaweicloud.com",
    "pathStyleAccess": true,
    ...
  }
}
```

## 测试验证

- 华为 OBS：建表、读写数据均正常，不再出现 `x-amz-content-sha256` 签名错误
- MinIO / SeaweedFS：行为不受影响（`stsUnavailable: true` 时同样生效，chunked encoding 禁用对标准 S3 兼容存储无害）

## 修改日期

2026-05-21