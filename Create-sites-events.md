
# Опис Kafka Event'ів для інфраструктурних операцій

---

## S3CreateEvent

**Kafka Topic:** `s3-create`

```
{
  "operationId": "string",      // UUID для відстеження операції
  "siteId": 123,                // ID сайту в CRM
  "domainName": "string",       // Домен, для якого створюється бакет
  "region": "string",           // AWS регіон (наприклад "us-east-1")
  "userId": 123                 // ID користувача-ініціатора
}
```



---

## CloudFrontCreateEvent

**Kafka Topic:** `cloudfront-create`

```
{
  "operationId": "string",
  "siteId": 123,
  "domainName": "string",
  "bucketName": "string",       // Назва S3 бакета
  "certificateArn": "string",   // ARN сертифікату в ACM 
  "region": "string",
  "userId": 123
}
```



---

## CertificateCreateEvent

**Kafka Topic:** `certificate-create`

```
{
  "operationId": "string",
  "siteId": 123,
  "domainName": "string",
  "userId": 123
  "distributionDomain": "string"
}
```


---

## DnsCreateEvent

**Kafka Topic:** `dns-create`

```
{
  "operationId": "string",           // UUID операції для трекінгу
  "siteId": 123,                    // ID сайту у CRM
  "domainName": "string",           // Домен, для якого створюється alias запис, напр. example.com
  "resourceDomain": "string",       // Цільовий домен/ресурс, напр. d123.cloudfront.net
  "aliasTargetZoneId": "string",    // Hosted Zone ID AWS (наприклад Z2FDTNDATAQYW2 для CloudFront)
  "recordType": "string",           // Тип запису, зазвичай A або AAAA
  "userId": 123                     // ID користувача
}

```