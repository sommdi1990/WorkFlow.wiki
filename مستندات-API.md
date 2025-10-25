# مستندات API

## URL پایه

```
http://localhost:8080/api
```

## تعریف‌های گردش کار

### دریافت تمام تعریف‌ها

```http
GET /workflow-definitions?page=0&size=20
```

**پاسخ:**

```json
{
  "content": [
    {
      "id": "uuid",
      "name": "استخدام کارمند",
      "description": "فرآیند کامل استخدام کارمند",
      "version": 1,
      "status": "ACTIVE",
      "definition": "{\"steps\": []}",
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ],
  "totalElements": 1,
  "totalPages": 1,
  "size": 20,
  "number": 0
}
```

### دریافت تعریف بر اساس ID

```http
GET /workflow-definitions/{id}
```

### ایجاد تعریف

```http
POST /workflow-definitions
Content-Type: application/json

{
  "name": "استخدام کارمند",
  "description": "فرآیند کامل استخدام کارمند",
  "status": "DRAFT",
  "definition": "{\"steps\": []}"
}
```

### به‌روزرسانی تعریف

```http
PUT /workflow-definitions/{id}
Content-Type: application/json

{
  "name": "نام به‌روزرسانی شده",
  "description": "توضیحات به‌روزرسانی شده"
}
```

### فعال‌سازی تعریف

```http
POST /workflow-definitions/{id}/activate
```

## نمونه‌های گردش کار

### دریافت تمام نمونه‌ها

```http
GET /workflow-instances?page=0&size=20
```

### شروع نمونه

```http
POST /workflow-instances/start/{workflowDefinitionId}?instanceName=نمونه من
Content-Type: application/json

{
  "employeeId": "123",
  "department": "مهندسی"
}
```

### به‌روزرسانی وضعیت نمونه

```http
PUT /workflow-instances/{id}/status?status=COMPLETED
```

### تکمیل نمونه

```http
POST /workflow-instances/{id}/complete
```

## پاسخ‌های خطا

### 400 درخواست نامعتبر

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "اعتبارسنجی ناموفق",
  "path": "/api/workflow-definitions"
}
```

### 404 یافت نشد

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "تعریف گردش کار یافت نشد",
  "path": "/api/workflow-definitions/uuid"
}
```

### 500 خطای داخلی سرور

```json
{
  "timestamp": "2024-01-01T00:00:00Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "اتصال پایگاه داده ناموفق",
  "path": "/api/workflow-definitions"
}
```

## کدهای وضعیت HTTP

| کد  | وضعیت                 | توضیح              |
|-----|-----------------------|--------------------|
| 200 | OK                    | درخواست موفق       |
| 201 | Created               | منبع جدید ایجاد شد |
| 400 | Bad Request           | درخواست نامعتبر    |
| 404 | Not Found             | منبع یافت نشد      |
| 500 | Internal Server Error | خطای داخلی سرور    |

## نمونه‌های استفاده

### ایجاد گردش کار جدید

```bash
curl -X POST http://localhost:8080/api/workflow-definitions \
  -H "Content-Type: application/json" \
  -d '{
    "name": "تأیید خرید",
    "description": "فرآیند تأیید خرید کالا",
    "status": "DRAFT",
    "definition": "{\"steps\": [{\"name\": \"بررسی\", \"type\": \"HUMAN_TASK\"}]}"
  }'
```

### شروع نمونه گردش کار

```bash
curl -X POST "http://localhost:8080/api/workflow-instances/start/uuid?instanceName=تأیید%20خرید%20شماره%201" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 1000,
    "department": "خرید",
    "requester": "احمد محمدی"
  }'
```

### دریافت وضعیت نمونه

```bash
curl http://localhost:8080/api/workflow-instances/uuid
```

### به‌روزرسانی وضعیت نمونه

```bash
curl -X PUT "http://localhost:8080/api/workflow-instances/uuid/status?status=COMPLETED"
```

## احراز هویت

در حال حاضر API احراز هویت ندارد، اما برای محیط تولید باید احراز هویت اضافه شود:

```http
Authorization: Bearer <token>
```

## محدودیت‌های نرخ

- حداکثر 100 درخواست در دقیقه
- حداکثر 1000 درخواست در ساعت
- حداکثر اندازه درخواست: 10MB

## نسخه‌بندی API

API از نسخه‌بندی URL استفاده می‌کند:

```
/api/v1/workflow-definitions
```

## مستندات Swagger

برای مستندات تعاملی API:

- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI Spec: http://localhost:8080/v3/api-docs
