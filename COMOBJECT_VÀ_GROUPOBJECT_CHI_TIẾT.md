# COMOBJECT VÀ GROUPOBJECT - MỐI QUAN HỆ CHI TIẾT

## Tổng quan

**ComObject** (trong XML/knxprod) và **GroupObject** (trong firmware/stack) là hai khái niệm liên quan nhưng khác nhau:
- **ComObject**: Định nghĩa trong XML, mô tả cấu hình communication object
- **GroupObject**: Instance trong runtime, đại diện cho communication object đang hoạt động

Chúng được **link với nhau** thông qua **ASAP** (Application Service Access Point), tương đương với **Number** trong XML.

---

## 1. COMOBJECT TRONG XML

### 1.1. Định nghĩa ComObject

**Trong XML (knxprod):**
```xml
<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" 
           Name="inputOnOff1" 
           Text="DI1 Input" 
           Number="1" 
           ObjectSize="1 Bit" 
           ReadFlag="Enabled" 
           WriteFlag="Disabled" 
           CommunicationFlag="Enabled" 
           TransmitFlag="Enabled" 
           UpdateFlag="Disabled" 
           ReadOnInitFlag="Disabled" 
           DatapointType="DPST-1-1" />
```

**Các thuộc tính quan trọng:**
- **`Id`**: ID duy nhất trong XML (chỉ dùng trong XML/ETS)
- **`Name`**: Tên nội bộ
- **`Text`**: Tên hiển thị trong ETS
- **`Number`**: **QUAN TRỌNG!** = ASAP trong firmware
- **`ObjectSize`**: Kích thước dữ liệu (1 Bit, 1 Byte, 2 Bytes, ...)
- **`ReadFlag`**: Cho phép đọc từ bus
- **`WriteFlag`**: Cho phép ghi lên bus
- **`CommunicationFlag`**: Cho phép communication
- **`TransmitFlag`**: Cho phép transmit
- **`DatapointType`**: Kiểu dữ liệu (DPST-1-1 = Switch)

### 1.2. ComObject Number = ASAP

**Quan trọng:**
- **`Number`** trong XML = **ASAP** (Application Service Access Point) trong firmware
- ASAP là số duy nhất để truy cập GroupObject
- ASAP bắt đầu từ 1 (không phải 0)

**Ví dụ:**
```xml
<ComObject Number="1" ... />   → ASAP = 1
<ComObject Number="19" ... />  → ASAP = 19
```

---

## 2. GROUPOBJECT TRONG FIRMWARE

### 2.1. Định nghĩa GroupObject

**Trong code (group_object.h):**
```cpp
class GroupObject
{
    private:
        uint16_t _asap = 0;              // Application Service Access Point
        GroupObjectTableObject* _table; // Link đến GroupObjectTable
        uint8_t* _data = 0;             // Buffer chứa giá trị
        uint8_t _dataLength = 0;        // Kích thước dữ liệu
        ComFlag _commFlag;              // Trạng thái communication
        bool _uninitialized;             // Chưa được khởi tạo
        
    public:
        uint16_t asap();                 // Lấy ASAP
        uint8_t* valueRef();             // Lấy pointer đến data
        bool value();                    // Lấy giá trị (cho DPT_Switch)
        void value(bool v);              // Set giá trị
        void callback(GroupObjectUpdatedHandler handler); // Đăng ký callback
        // ...
};
```

### 2.2. GroupObject được tạo từ ComObject

**Quy trình:**
1. ETS download ComObject definitions vào thiết bị
2. Stack tạo GroupObjectTable từ ComObject definitions
3. Stack tạo GroupObject instances với ASAP từ ComObject Number

---

## 3. QUY TRÌNH LINK: XML → ETS → STACK → FIRMWARE

### 3.1. Bước 1: XML → ETS

**Trong XML:**
```xml
<ComObject Number="1" Name="inputOnOff1" Text="DI1 Input" 
           ObjectSize="1 Bit" ReadFlag="Enabled" ... />
```

**ETS:**
- Đọc XML
- Parse ComObject definition
- Lưu vào internal database với Number=1
- Hiển thị "DI1 Input" trong UI

### 3.2. Bước 2: ETS → Stack (Download)

**ETS gửi Load Procedure:**
- Gửi ComObject definition với Number=1
- Gửi Flags (ReadFlag, WriteFlag, ...)
- Gửi ObjectSize, DatapointType

**Stack nhận và lưu:**
- Lưu vào GroupObjectTable trong memory
- Lưu ASAP=1 (từ Number=1)
- Lưu Flags, ObjectSize, DatapointType

### 3.3. Bước 3: Stack → GroupObject Instance

**Khi khởi động (initGroupObjects):**
```cpp
bool GroupObjectTableObject::initGroupObjects()
{
    uint16_t goCount = ntohs(_tableData[0]);  // Số lượng ComObjects
    
    _groupObjects = new GroupObject[goCount];
    _groupObjectCount = goCount;
    
    for (uint16_t asap = 1; asap <= goCount; asap++)
    {
        GroupObject& go = _groupObjects[asap - 1];
        go._asap = asap;                      // Set ASAP từ ComObject Number
        go._table = this;
        
        go._dataLength = go.goSize();         // Từ ObjectSize trong XML
        size_t sizeInMemory = go.sizeInMemory();
        go._data = new uint8_t[sizeInMemory];
        memset(go._data, 0, sizeInMemory);
        
        if (go.valueReadOnInit())             // Từ ReadOnInitFlag trong XML
            go.requestObjectRead();
    }
    
    return true;
}
```

**Kết quả:**
- GroupObject[0] có ASAP=1 (từ ComObject Number="1")
- GroupObject[1] có ASAP=2 (từ ComObject Number="2")
- ...

### 3.4. Bước 4: Firmware truy cập GroupObject

**Trong code:**
```cpp
// Lấy GroupObject theo ASAP
GroupObject& go = knx.getGroupObject(1);  // ASAP=1 = ComObject Number="1"

// Hoặc dùng macro
#define goInputOnOff(i) knx.getGroupObject(i + 1)
GroupObject& di1 = goInputOnOff(0);  // ASAP=1
```

**Trong stack (knx_facade.h):**
```cpp
GroupObject& getGroupObject(uint16_t goNr)
{
    return _bau.groupObjectTable().get(goNr);  // goNr = ASAP
}
```

**Trong GroupObjectTableObject:**
```cpp
GroupObject& GroupObjectTableObject::get(uint16_t asap)
{
    return _groupObjects[asap - 1];  // ASAP bắt đầu từ 1, array từ 0
}
```

---

## 4. MAPPING CHI TIẾT: COMOBJECT → GROUPOBJECT

### 4.1. Bảng Mapping

| Thuộc tính ComObject (XML) | Thuộc tính GroupObject (Firmware) | Cách truy cập |
|---------------------------|----------------------------------|---------------|
| **Number** | **`_asap`** | `go.asap()` |
| **ObjectSize** | **`_dataLength`** | `go.valueSize()` |
| **ReadFlag** | **Flags trong table** | `go.readEnable()` |
| **WriteFlag** | **Flags trong table** | `go.writeEnable()` |
| **CommunicationFlag** | **Flags trong table** | `go.communicationEnable()` |
| **TransmitFlag** | **Flags trong table** | `go.transmitEnable()` |
| **ReadOnInitFlag** | **Flags trong table** | `go.valueReadOnInit()` |
| **DatapointType** | **`_datapointType`** | `go.dataPointType()` |
| **Value** | **`_data`** | `go.value()` hoặc `go.valueRef()` |

### 4.2. Ví dụ cụ thể

**ComObject trong XML:**
```xml
<ComObject Number="1" 
           Name="inputOnOff1" 
           Text="DI1 Input" 
           ObjectSize="1 Bit" 
           ReadFlag="Enabled" 
           WriteFlag="Disabled" 
           CommunicationFlag="Enabled" 
           TransmitFlag="Enabled" 
           DatapointType="DPST-1-1" />
```

**GroupObject trong Firmware:**
```cpp
GroupObject& go = knx.getGroupObject(1);  // ASAP=1

// Truy cập các thuộc tính
uint16_t asap = go.asap();                    // = 1
bool canRead = go.readEnable();                // = true (từ ReadFlag="Enabled")
bool canWrite = go.writeEnable();              // = false (từ WriteFlag="Disabled")
bool canComm = go.communicationEnable();       // = true (từ CommunicationFlag="Enabled")
bool canTransmit = go.transmitEnable();        // = true (từ TransmitFlag="Enabled")
size_t size = go.valueSize();                  // = 1 (từ ObjectSize="1 Bit")
Dpt dpt = go.dataPointType();                 // = DPT_Switch (từ DatapointType="DPST-1-1")

// Đọc/ghi giá trị
bool value = go.value();                       // Đọc giá trị
go.value(true);                                // Ghi giá trị
```

---

## 5. ADDRESS TABLE VÀ ASSOCIATION TABLE

### 5.1. Address Table (Group Address → TSAP)

**Address Table** map Group Address → TSAP (Transport Service Access Point):
```
Group Address 1/1/1 → TSAP 1
Group Address 1/1/2 → TSAP 2
```

**Trong code:**
```cpp
uint16_t AddressTableObject::getTsap(uint16_t groupAddress)
{
    // Tìm TSAP từ Group Address
    for (uint16_t i = 1; i <= size; i++)
        if (ntohs(_groupAddresses[i]) == groupAddress)
            return i;  // TSAP
    return 0;
}
```

### 5.2. Association Table (TSAP → ASAP)

**Association Table** map TSAP → ASAP (Application Service Access Point):
```
TSAP 1 → ASAP 1
TSAP 2 → ASAP 19
```

**Trong code:**
```cpp
int32_t AssociationTableObject::translateAsap(uint16_t asap)
{
    // Tìm TSAP từ ASAP
    for (uint16_t i = 0; i < entryCount(); i++)
        if (getASAP(i) == asap)
            return getTSAP(i);  // TSAP
    return -1;
}
```

### 5.3. Quy trình: Group Address → GroupObject

**Khi nhận telegram từ bus:**

1. **Parse telegram:**
   - Đọc Group Address (ví dụ: 1/1/1)

2. **Tìm TSAP từ Address Table:**
   ```cpp
   uint16_t tsap = addressTable.getTsap(0x0101);  // 1/1/1 = 0x0101 → TSAP=1
   ```

3. **Tìm ASAP từ Association Table:**
   ```cpp
   int32_t asap = associationTable.translateAsap(tsap);  // TSAP=1 → ASAP=1
   ```

4. **Lấy GroupObject từ ASAP:**
   ```cpp
   GroupObject& go = groupObjectTable.get(asap);  // ASAP=1 → GroupObject[0]
   ```

5. **Update GroupObject:**
   ```cpp
   updateGroupObject(go, data, length);  // Copy data vào go._data
   ```

**Sơ đồ:**
```
Group Address (1/1/1)
    ↓
Address Table → TSAP (1)
    ↓
Association Table → ASAP (1)
    ↓
GroupObjectTable → GroupObject[0] (ASAP=1)
    ↓
Update _data buffer
    ↓
Gọi callback nếu có
```

---

## 6. VÍ DỤ HOÀN CHỈNH

### 6.1. ComObject trong XML

```xml
<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" 
           Name="inputOnOff1" 
           Text="DI1 Input" 
           Number="1" 
           ObjectSize="1 Bit" 
           ReadFlag="Enabled" 
           WriteFlag="Disabled" 
           CommunicationFlag="Enabled" 
           TransmitFlag="Enabled" 
           DatapointType="DPST-1-1" />
```

### 6.2. ETS Link với Group Address

**Trong ETS:**
- ComObject "DI1 Input" (Number=1) → Group Address 1/1/1

**Kết quả:**
- Address Table: 1/1/1 → TSAP 1
- Association Table: TSAP 1 → ASAP 1

### 6.3. Stack tạo GroupObject

**Khi khởi động:**
```cpp
// initGroupObjects() tạo GroupObject[0] với ASAP=1
GroupObject& go = _groupObjects[0];
go._asap = 1;
go._dataLength = 1;  // 1 Bit
go._data = new uint8_t[1];
```

### 6.4. Firmware sử dụng

**Trong code:**
```cpp
// Lấy GroupObject theo ASAP
GroupObject& di1Input = knx.getGroupObject(1);  // ASAP=1

// Cấu hình
di1Input.dataPointType(DPT_Switch);

// Đăng ký callback
di1Input.callback([](GroupObject& go) {
    bool value = go.value();
    // Xử lý giá trị
});

// Gửi giá trị lên bus
di1Input.value(true);  // Tự động gửi telegram với Group Address 1/1/1
```

### 6.5. Khi nhận telegram

**Telegram từ bus:**
- Group Address: 1/1/1
- Data: 0x01 (ON)

**Stack xử lý:**
```cpp
// 1. Tìm TSAP từ Address Table
uint16_t tsap = addressTable.getTsap(0x0101);  // = 1

// 2. Tìm ASAP từ Association Table
int32_t asap = associationTable.translateAsap(tsap);  // = 1

// 3. Lấy GroupObject
GroupObject& go = groupObjectTable.get(asap);  // GroupObject[0]

// 4. Update data
updateGroupObject(go, data, length);  // go._data[0] = 0x01

// 5. Gọi callback
if (go.callback())
    go.callback()(go);  // Gọi callback function
```

**Firmware nhận:**
```cpp
void callback(GroupObject& go)
{
    bool value = go.value();  // = true
    // Xử lý: bật đèn, đóng relay, ...
}
```

---

## 7. CẤU TRÚC DỮ LIỆU TRONG MEMORY

### 7.1. GroupObjectTable trong Memory

**Cấu trúc:**
```
GroupObjectTable:
  [Header: 2 bytes]
    - Entry Count (số lượng ComObjects)
  
  [Entry 1: variable size]
    - Flags (2 bytes): ReadFlag, WriteFlag, CommunicationFlag, ...
    - ASAP = 1 (implicit, từ index)
    - Data Type, ObjectSize (từ ComObject definition)
  
  [Entry 2: variable size]
    - Flags (2 bytes)
    - ASAP = 2 (implicit)
    - ...
```

### 7.2. GroupObject trong RAM

**Cấu trúc:**
```cpp
GroupObject {
    uint16_t _asap;              // = 1 (từ ComObject Number)
    GroupObjectTableObject* _table; // Link đến table
    uint8_t* _data;              // Buffer chứa giá trị (1 byte cho 1 Bit)
    uint8_t _dataLength;         // = 1 (từ ObjectSize="1 Bit")
    ComFlag _commFlag;           // Trạng thái (Updated, Ok, ...)
    GroupObjectUpdatedHandler _updateHandler; // Callback function
    Dpt _datapointType;          // = DPT_Switch (từ DatapointType)
}
```

---

## 8. TÓM TẮT MỐI QUAN HỆ

### 8.1. Mapping chính

| ComObject (XML) | GroupObject (Firmware) | Link |
|-----------------|------------------------|------|
| **Number** | **ASAP** | **Trực tiếp: Number = ASAP** |
| Definition | Instance | Tạo từ definition |
| Static | Dynamic | Runtime object |

### 8.2. Quy trình link

```
1. XML: ComObject Number="1"
   ↓
2. ETS: Parse và hiển thị
   ↓
3. ETS: Link với Group Address 1/1/1
   ↓
4. Download: Gửi definition vào thiết bị
   ↓
5. Stack: Lưu vào GroupObjectTable
   ↓
6. Khởi động: Tạo GroupObject[0] với ASAP=1
   ↓
7. Firmware: knx.getGroupObject(1) → GroupObject[0]
   ↓
8. Runtime: Sử dụng GroupObject để đọc/ghi
```

### 8.3. Quy trình xử lý telegram

```
Telegram: Group Address 1/1/1
   ↓
Address Table: 1/1/1 → TSAP 1
   ↓
Association Table: TSAP 1 → ASAP 1
   ↓
GroupObjectTable: ASAP 1 → GroupObject[0]
   ↓
Update: go._data = telegram data
   ↓
Callback: go.callback()(go)
```

---

## 9. KẾT LUẬN

### 9.1. Điểm quan trọng

1. ✅ **ComObject Number = GroupObject ASAP**
   - Number trong XML = ASAP trong firmware
   - ASAP là key để truy cập GroupObject

2. ✅ **ComObject là definition, GroupObject là instance**
   - ComObject: Định nghĩa trong XML
   - GroupObject: Instance trong runtime

3. ✅ **Link qua Address Table và Association Table**
   - Group Address → TSAP (Address Table)
   - TSAP → ASAP (Association Table)
   - ASAP → GroupObject (GroupObjectTable)

4. ✅ **Flags từ ComObject được lưu trong GroupObjectTable**
   - ReadFlag, WriteFlag, CommunicationFlag, ...
   - Truy cập qua `go.readEnable()`, `go.writeEnable()`, ...

### 9.2. Code pattern

**Trong firmware:**
```cpp
// 1. Lấy GroupObject theo ASAP (từ ComObject Number)
GroupObject& go = knx.getGroupObject(1);  // ASAP=1 = ComObject Number="1"

// 2. Cấu hình
go.dataPointType(DPT_Switch);

// 3. Đăng ký callback
go.callback([](GroupObject& go) {
    // Xử lý khi có update
});

// 4. Đọc/ghi giá trị
bool value = go.value();
go.value(true);
```

**Kết luận:** ComObject và GroupObject được link với nhau thông qua ASAP (Application Service Access Point), tương đương với Number trong XML. Stack tự động quản lý việc tạo GroupObject từ ComObject definitions và xử lý mapping qua Address Table và Association Table.

