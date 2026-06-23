# Savico CRM – Tài liệu API tích hợp CRM ↔ Cyber

> **Phiên bản:** 1.0.0  
> **Base URL:** `https://<crm-domain>`  
> **Định dạng dữ liệu:** JSON (`Content-Type: application/json`)

---

## Mục lục

1. [Xác thực (Authentication)](#1-xác-thực)
2. [Quy ước chung](#2-quy-ước-chung)
3. [API I – Đẩy dữ liệu gọi nhắc (Cyber → CRM)](#3-api-i--đẩy-dữ-liệu-gọi-nhắc)
4. [API II – Lấy kết quả gọi nhắc (CRM → Cyber)](#4-api-ii--lấy-kết-quả-gọi-nhắc)
5. [API III – Đồng bộ khiếu nại](#5-api-iii--đồng-bộ-khiếu-nại)
6. [API IV – Đồng bộ thắc mắc](#6-api-iv--đồng-bộ-thắc-mắc)
7. [Mã lỗi](#7-mã-lỗi)

---

## 1. Xác thực

Tất cả API đều yêu cầu xác thực qua **một trong hai** header sau:

### Cách 1 – API Key
```
X-API-Key: <api_key>
```

### Cách 2 – JWT Bearer Token
```
Authorization: Bearer <jwt_token>
```

> API Key phải được cấp scope **`cyber_sync`** bởi quản trị viên CRM.

---

## 2. Quy ước chung

### Định dạng ngày giờ
Hỗ trợ các format sau (khuyến nghị dùng format `dd/MM/yyyy HH:mm:ss`):
- `dd/MM/yyyy HH:mm:ss` — ví dụ: `17/06/2025 08:30:00`
- `dd/MM/yyyy` — ví dụ: `17/06/2025`
- `yyyy-MM-dd HH:mm:ss`
- `yyyy-MM-dd`

### Phân trang
Tất cả API trả danh sách đều hỗ trợ query params:

| Param | Kiểu | Mặc định | Mô tả |
|-------|------|----------|-------|
| `page` | integer | `1` | Trang hiện tại |
| `limit` | integer | `50` | Số bản ghi / trang (tối đa 200) |

### Cấu trúc response thành công
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 120,
    "pages": 3
  }
}
```

### Cấu trúc response lỗi
```json
{
  "success": false,
  "error": "Mô tả lỗi",
  "code": 400
}
```

---

## 3. API I – Đẩy dữ liệu gọi nhắc

**Luồng:** Cyber → CRM  
**Tần suất:** Hàng ngày (~01:00)

### `POST /api/v1/cyber/call-records`

Cyber đẩy danh sách bản ghi gọi nhắc vào CRM. Nếu `recordId` đã tồn tại thì cập nhật, chưa có thì tạo mới.

#### Request Body

Chấp nhận **array** hoặc **single object**.

```json
[
  {
    "recordId": "REC-2025-001",
    "branchCode": "HN01",
    "callDate": "17/06/2025",
    "repairOrderNo": "LO-2025-0001",
    "repairOrderStatus": "CLOSED",
    "repairOrderDate": "10/06/2025 08:00:00",
    "repairMonth": 6,
    "settlementDate": "15/06/2025 17:00:00",
    "vehicleDeliveryDate": "15/06/2025 16:30:00",
    "monthlyRepairOrderCount": 3,
    "customerName": "Nguyễn Văn A",
    "phone": "0901234567",
    "address": "123 Đường Láng, Hà Nội",
    "contactPerson": "Trần Văn B",
    "contactPhone": "0912345678",
    "vehicleKm": 15000.5,
    "vehicleType": "Toyota Camry",
    "vehicleColor": "Trắng",
    "purchaseDate": "01/01/2023",
    "vinNo": "VIN123456789",
    "engineNo": "ENG987654",
    "licensePlate": "30A-12345",
    "firstRepair": false,
    "hasAppointment": true,
    "monthsSinceLastRepair": 3,
    "repairContent": "Thay dầu máy, kiểm tra phanh",
    "serviceAdvisor": "Lê Văn C",
    "description": "Khách yêu cầu kiểm tra tổng quát",
    "workshopTeam": "Tổ 1",
    "technician": "Phạm Văn D",
    "salesConsultant": "Hoàng Văn E",
    "salesTeam": "Tổ bán hàng A"
  }
]
```

#### Mô tả các trường

| Trường | Kiểu | Bắt buộc | Mô tả |
|--------|------|----------|-------|
| `recordId` | string | ✅ | Mã định danh bản ghi (unique key) |
| `branchCode` | string | | Mã đơn vị/showroom |
| `callDate` | date | | Ngày gọi nhắc |
| `repairOrderNo` | string | | Số lệnh sửa chữa |
| `repairOrderStatus` | string | | Trạng thái lệnh |
| `repairOrderDate` | datetime | | Ngày mở lệnh |
| `repairMonth` | integer | | Tháng mở lệnh |
| `settlementDate` | datetime | | Ngày quyết toán |
| `vehicleDeliveryDate` | datetime | | Ngày xe ra |
| `monthlyRepairOrderCount` | integer | | SL lệnh trong tháng |
| `customerName` | string | | Tên khách hàng |
| `phone` | string | | Điện thoại KH |
| `address` | string | | Địa chỉ |
| `contactPerson` | string | | Tên lái xe / người liên hệ |
| `contactPhone` | string | | Điện thoại lái xe |
| `vehicleKm` | float | | Số km xe |
| `vehicleType` | string | | Loại xe |
| `vehicleColor` | string | | Màu xe |
| `purchaseDate` | date | | Ngày mua xe |
| `vinNo` | string | | Số khung VIN |
| `engineNo` | string | | Số máy |
| `licensePlate` | string | | Biển số xe |
| `firstRepair` | boolean | | Xe sửa lần đầu |
| `hasAppointment` | boolean | | Xe có hẹn trước |
| `monthsSinceLastRepair` | integer | | Số tháng từ lần sửa gần nhất |
| `repairContent` | string | | Nội dung sửa chữa |
| `serviceAdvisor` | string | | Cố vấn dịch vụ |
| `description` | string | | Diễn giải |
| `workshopTeam` | string | | Tổ thực hiện |
| `technician` | string | | Kỹ thuật viên |
| `salesConsultant` | string | | Nhân viên bán hàng |
| `salesTeam` | string | | Tổ bán hàng |

#### Response

```json
{
  "success": true,
  "message": "Processed 5 records (3 created, 2 updated)",
  "created": 3,
  "updated": 2,
  "errors": []
}
```

| Trường | Mô tả |
|--------|-------|
| `created` | Số bản ghi mới tạo |
| `updated` | Số bản ghi đã cập nhật |
| `errors` | Danh sách lỗi theo từng bản ghi (nếu có) |

---

## 4. API II – Lấy kết quả gọi nhắc

**Luồng:** CRM → Cyber  
**Mô tả:** Cyber polling để lấy kết quả các bản ghi đã được nhân viên CRM gọi xử lý.

### `GET /api/v1/cyber/call-records/results`

#### Query Parameters

| Param | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `fromDate` | datetime | ✅ | Từ ngày (dd/MM/yyyy hoặc dd/MM/yyyy HH:mm:ss) |
| `toDate` | datetime | ✅ | Đến ngày |
| `page` | integer | | Trang (mặc định 1) |
| `limit` | integer | | Số bản ghi/trang (tối đa 500, mặc định 100) |

#### Ví dụ request

```
GET /api/v1/cyber/call-records/results?fromDate=01/06/2025&toDate=17/06/2025
X-API-Key: <api_key>
```

#### Response

```json
{
  "success": true,
  "data": [
    {
      "recordId": "REC-2025-001",
      "contactChannel": "PHONE",
      "overallRating": "SATISFIED",
      "overallComment": "Khách hài lòng với dịch vụ",
      "callResult": "CONTACTED",
      "callReason": null,
      "callNote": "Khách phản hồi tốt",
      "state": "done"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 100,
    "total": 1,
    "pages": 1
  }
}
```

#### Mô tả trường kết quả

| Trường | Mô tả |
|--------|-------|
| `recordId` | Mã định danh bản ghi (khớp với API I) |
| `contactChannel` | Mã hình thức liên lạc |
| `overallRating` | Mã đánh giá chung |
| `overallComment` | Diễn giải đánh giá |
| `callResult` | Mã kết quả liên hệ |
| `callReason` | Mã lý do (nếu không liên lạc được) |
| `callNote` | Ghi chú cuộc gọi |
| `state` | Trạng thái: `new` / `called` / `done` / `failed` |

> **Lưu ý:** Chỉ trả về các bản ghi có `state` = `called`, `done`, hoặc `failed`.

---

## 5. API III – Đồng bộ khiếu nại

### 5.1 Lấy danh sách khiếu nại

**Luồng:** CRM → Cyber

### `GET /api/v1/cyber/complaints`

#### Query Parameters

| Param | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `fromDate` | datetime | ✅ | Từ ngày cập nhật |
| `toDate` | datetime | ✅ | Đến ngày cập nhật |
| `page` | integer | | Trang (mặc định 1) |
| `limit` | integer | | Số bản ghi/trang (tối đa 200, mặc định 50) |

#### Ví dụ request

```
GET /api/v1/cyber/complaints?fromDate=01/06/2025&toDate=17/06/2025&page=1&limit=20
X-API-Key: <api_key>
```

#### Response

```json
{
  "success": true,
  "data": [ { /* xem cấu trúc mục 5.3 */ } ],
  "pagination": { "page": 1, "limit": 20, "total": 5, "pages": 1 }
}
```

---

### 5.2 Lấy chi tiết một khiếu nại

### `GET /api/v1/cyber/complaints/{ticketCode}`

```
GET /api/v1/cyber/complaints/KN202506001
X-API-Key: <api_key>
```

#### Response

```json
{
  "success": true,
  "data": { /* xem cấu trúc mục 5.3 */ }
}
```

---

### 5.3 Tạo / cập nhật khiếu nại

**Luồng:** Cyber → CRM  
Nếu `ticketCode` đã tồn tại thì cập nhật, chưa có thì tạo mới (CRM tự sinh mã).

### `POST /api/v1/cyber/complaints`

#### Request Body

```json
{
  "ticketCode": "KN202506001",
  "branchCode": "HN01",

  "customerInfo": {
    "customerName": "Nguyễn Văn A",
    "customerPhone": "0901234567",
    "driverName": "Trần Văn B",
    "driverPhone": "0912345678",
    "address": "123 Đường Láng, Hà Nội",
    "customerNote": "Khách VIP",
    "vipCustomer": true
  },

  "vehicleInfo": {
    "vehicleModel": "Toyota Camry 2023",
    "mileage": 25000,
    "vinNo": "VIN123456789",
    "licensePlate": "30A-12345",
    "serviceAdvisor": "Lê Văn C",
    "technician": "Phạm Văn D",
    "purchaseDate": "01/01/2023",
    "salesConsultant": "Hoàng Văn E",
    "salesTeam": "Tổ A"
  },

  "generalInfo": {
    "createdDate": "01/06/2025 09:00:00",
    "receivedDate": "01/06/2025 10:00:00",
    "source": "HOTLINE",
    "receiver": "Nguyễn Thị F",
    "referenceNo": "LO-2025-0001",
    "handlingDealer": "Toyota Thăng Long",
    "salesDealer": "Toyota Mỹ Đình",
    "serviceDealer": "Toyota Thăng Long",
    "ticketType": "COMPLAINT",
    "ticketNo": "PKN-001",
    "status": "PROCESSING",
    "excludedDays": 2
  },

  "resolutionInfo": {
    "closedDate": "10/06/2025 17:00:00",
    "resolutionDays": 7,
    "resolutionResult": true,
    "failureReason": null
  },

  "customerSatisfaction": {
    "satisfactionLevel": "SATISFIED",
    "satisfactionReason": "Giải quyết nhanh chóng"
  },

  "complaintDetail": {
    "complaintContent": "Xe bị rung lắc khi chạy tốc độ cao",
    "customerRequest": "Yêu cầu sửa chữa và bồi thường chi phí",
    "categoryCode": "PRODUCT",
    "categoryName": "Sản phẩm",
    "issueCode": "VIBRATION",
    "issueName": "Rung lắc",
    "partCode": "WHEEL",
    "partName": "Bánh xe",
    "symptomCode": "VIBRATION_HIGH_SPEED",
    "symptomName": "Rung ở tốc độ cao"
  },

  "rootCause": {
    "causeContent": "Lốp xe mòn không đều do cân bằng động lệch",
    "defectConfirmed": "Có",
    "defectType": "OBJECTIVE",
    "defectName": "Lỗi khách quan",
    "responsibleDepartmentCode": "SERVICE",
    "responsibleDepartmentName": "Bộ phận dịch vụ",
    "responsibleEmployeeCode": "EMP001",
    "responsibleEmployeeName": "Phạm Văn D"
  },

  "solution": {
    "solutionContent": "Cân bằng động và thay lốp mới miễn phí"
  },

  "processLogs": [
    { "processDate": "02/06/2025", "processContent": "Tiếp nhận và phân công" },
    { "processDate": "05/06/2025", "processContent": "Kiểm tra xe và xác nhận lỗi" },
    { "processDate": "10/06/2025", "processContent": "Hoàn thành sửa chữa, bàn giao xe" }
  ],

  "lessonLearned": {
    "lessonLearned": "Cần kiểm tra cân bằng định kỳ",
    "actionTaken": "Bổ sung vào quy trình kiểm tra định kỳ"
  },

  "complaintAssessment": {
    "severity": "MEDIUM",
    "responsibility": "DEALER",
    "responsibilityReason": "Do quy trình kiểm tra chưa đầy đủ",
    "nonFixCase": false,
    "goodwillApplied": true,
    "goodwillDetail": "Tặng gói bảo dưỡng",
    "repeatedComplaint": false
  }
}
```

#### Mô tả các nhóm trường

| Nhóm | Mô tả |
|------|-------|
| `ticketCode` | Mã khiếu nại (để trống khi tạo mới, CRM tự sinh dạng `KN2506xxxxx`) |
| `branchCode` | Mã đơn vị |
| `customerInfo` | Thông tin khách hàng |
| `vehicleInfo` | Thông tin xe |
| `generalInfo` | Thông tin chung: nguồn, người tiếp nhận, loại phiếu, trạng thái |
| `generalInfo.excludedDays` | Số ngày không tính vào thời gian giải quyết |
| `resolutionInfo` | Thông tin kết quả xử lý |
| `customerSatisfaction` | Mức độ hài lòng |
| `complaintDetail` | Nội dung khiếu nại: lĩnh vực, vấn đề, bộ phận, hiện tượng |
| `rootCause` | Nguyên nhân: nội dung, loại lỗi, bộ phận/nhân viên chịu trách nhiệm |
| `solution` | Hướng giải quyết |
| `processLogs` | Tiến trình xử lý (array, mỗi phần tử gồm `processDate` + `processContent`) |
| `lessonLearned` | Tổng kết rút kinh nghiệm |
| `complaintAssessment` | Đánh giá: mức độ nghiêm trọng, trách nhiệm, non-fix, thiện chí |

#### Response

```json
{
  "success": true,
  "message": "Complaint created successfully",
  "ticketCode": "KN202506001",
  "id": 42
}
```

| HTTP Status | Ý nghĩa |
|-------------|---------|
| `201` | Tạo mới thành công |
| `200` | Cập nhật thành công |

---

## 6. API IV – Đồng bộ thắc mắc

### 6.1 Lấy danh sách thắc mắc

**Luồng:** CRM → Cyber

### `GET /api/v1/cyber/inquiries`

#### Query Parameters

| Param | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `fromDate` | datetime | ✅ | Từ ngày cập nhật |
| `toDate` | datetime | ✅ | Đến ngày cập nhật |
| `page` | integer | | Trang (mặc định 1) |
| `limit` | integer | | Số bản ghi/trang (tối đa 200, mặc định 50) |

---

### 6.2 Lấy chi tiết một thắc mắc

### `GET /api/v1/cyber/inquiries/{ticketCode}`

```
GET /api/v1/cyber/inquiries/TM202506001
X-API-Key: <api_key>
```

---

### 6.3 Tạo / cập nhật thắc mắc

### `POST /api/v1/cyber/inquiries`

#### Request Body

```json
{
  "ticketCode": "TM202506001",
  "branchCode": "HN01",

  "customerInfo": {
    "customerName": "Lê Thị B",
    "customerPhone": "0987654321",
    "driverName": null,
    "driverPhone": null,
    "address": "456 Trần Duy Hưng, Hà Nội",
    "customerNote": null
  },

  "vehicleInfo": {
    "vehicleModel": "Toyota Fortuner",
    "mileage": 10000,
    "vinNo": "VIN987654321",
    "licensePlate": "51A-99999",
    "serviceAdvisor": "Trần Văn G",
    "technician": null,
    "purchaseDate": "01/06/2024",
    "salesConsultant": "Nguyễn Văn H",
    "salesTeam": "Tổ B"
  },

  "generalInfo": {
    "createdDate": "17/06/2025 10:00:00",
    "receivedDate": "17/06/2025 10:05:00",
    "responseDate": "17/06/2025 14:00:00",
    "source": "ZALO",
    "receiver": "Phạm Thị I",
    "referenceNo": null,
    "handlingDealer": "Toyota Thăng Long",
    "salesDealer": "Toyota Cầu Giấy",
    "serviceDealer": null,
    "ticketType": "INQUIRY",
    "ticketNo": "PTM-001",
    "status": "CLOSED"
  },

  "inquiryDetail": {
    "question": "Bảo hành động cơ có áp dụng khi xe chạy quá 100.000 km không?",
    "answer": "Bảo hành động cơ áp dụng đến 100.000 km hoặc 5 năm tùy điều kiện nào đến trước.",
    "inquiryCategoryCode": "SALES",
    "inquiryCategoryName": "Bán hàng",
    "inquiryIssueCode": "WARRANTY",
    "inquiryIssueName": "Bảo hành"
  },

  "resolutionInfo": {
    "closedDate": "17/06/2025 14:00:00",
    "resolutionDays": 0,
    "resolutionResult": true,
    "failureReason": null
  },

  "customerSatisfaction": {
    "satisfactionLevel": "VERY_SATISFIED",
    "satisfactionReason": null
  },

  "answeredFirstCall": true,
  "answeredWithin4Hours": true,
  "reason": null,
  "otherNote": false
}
```

#### Mô tả các nhóm trường

| Nhóm | Mô tả |
|------|-------|
| `ticketCode` | Mã thắc mắc (để trống khi tạo mới, CRM tự sinh dạng `TM2506xxxxx`) |
| `branchCode` | Mã đơn vị |
| `customerInfo` | Thông tin khách hàng |
| `vehicleInfo` | Thông tin xe |
| `generalInfo` | Thông tin chung; `responseDate` = ngày trả phiếu |
| `inquiryDetail` | Nội dung thắc mắc: câu hỏi, câu trả lời, lĩnh vực, vấn đề |
| `resolutionInfo` | Kết quả xử lý |
| `customerSatisfaction` | Mức độ hài lòng |
| `answeredFirstCall` | boolean – Trả lời ngay trong cuộc gọi đầu |
| `answeredWithin4Hours` | boolean – Trả lời trong vòng 4 tiếng |
| `reason` | Lý do nếu không đáp ứng chỉ tiêu chất lượng |
| `otherNote` | boolean – Ghi chú khác |

#### Response

```json
{
  "success": true,
  "message": "Inquiry created successfully",
  "ticketCode": "TM202506001",
  "id": 15
}
```

---

## 7. Mã lỗi

| HTTP Status | Mô tả |
|-------------|-------|
| `200` | Thành công |
| `201` | Tạo mới thành công |
| `400` | Dữ liệu đầu vào không hợp lệ |
| `401` | Chưa xác thực hoặc token hết hạn |
| `403` | Không có quyền (scope không đủ) |
| `404` | Không tìm thấy bản ghi |
| `429` | Quá nhiều request (rate limit) |
| `500` | Lỗi hệ thống |

### Ví dụ lỗi 400

```json
{
  "success": false,
  "error": "fromDate and toDate are required",
  "code": 400
}
```

### Ví dụ lỗi 401

```json
{
  "success": false,
  "error": "Unauthorized",
  "code": 401
}
```

---

## Phụ lục – Danh mục mã master data

> Liên hệ quản trị viên CRM để lấy danh sách đầy đủ các mã sau.

| Danh mục | Dùng trong trường |
|----------|------------------|
| Mã đơn vị (`branchCode`) | API I, III, IV |
| Mã hình thức liên lạc (`contactChannel`) | API II |
| Mã kết quả liên hệ (`callResult`) | API II |
| Mã lý do (`callReason`) | API II |
| Mã đánh giá chung (`overallRating`) | API II |
| Mã nguồn tiếp nhận (`source`) | API III, IV |
| Mã loại phiếu (`ticketType`) | API III, IV |
| Mã trạng thái (`status`) | API III, IV |
| Mã mức độ hài lòng (`satisfactionLevel`) | API III, IV |
| Mã lĩnh vực khiếu nại (`categoryCode`) | API III |
| Mã vấn đề khiếu nại (`issueCode`) | API III |
| Mã bộ phận hư hỏng (`partCode`) | API III |
| Mã hiện tượng (`symptomCode`) | API III |
| Mã loại lỗi (`defectType`) | API III |
| Mã mức độ nghiêm trọng (`severity`) | API III |
| Mã trách nhiệm (`responsibility`) | API III |
| Mã lĩnh vực thắc mắc (`inquiryCategoryCode`) | API IV |
| Mã vấn đề thắc mắc (`inquiryIssueCode`) | API IV |
