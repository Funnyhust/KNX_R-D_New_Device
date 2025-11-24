# QUY TRÌNH ĐẦY ĐỦ: TỪ KNXPROD ĐẾN STM32 VÀ SỬ DỤNG

## Tổng quan

Tài liệu này mô tả quy trình đầy đủ từ file `.knxprod` đến việc nạp cấu hình vào STM32, lưu trữ trong KNX stack, và sử dụng trong ứng dụng.

---

## BƯỚC 1: TẠO FILE KNXPROD BẰNG KAENX CREATOR

### 1.1. Tạo Application Program

1. **Mở Kaenx Creator**
2. **Tạo Application Program mới:**
   - Application Number: 2023
   - Application Version: 1
   - Mask Version: MV-07B0
   - **LoadProcedureStyle: MergedProcedure** (quan trọng!)

### 1.2. Định nghĩa Parameters

**Ví dụ với H8I8O:**

```xml
<Parameter Id="M-00FA_A-07E7-01-A46D_P-1" Name="ProgButton" 
           ParameterType="Pin" Value="0">
  <Memory CodeSegment="M-00FA_A-07E7-01-A46D_RS-04-00000" 
          Offset="0" BitOffset="0" />
</Parameter>

<Parameter Id="M-00FA_A-07E7-01-A46D_P-3" Name="DI1" 
           ParameterType="Mode" Value="0">
  <Memory CodeSegment="M-00FA_A-07E7-01-A46D_RS-04-00000" 
          Offset="2" BitOffset="0" />
</Parameter>
```

**Kết quả:**
- File `.knxprod` được tạo
- File `.xml` chứa định nghĩa Application Program
- Parameters được map với offsets trong RelativeSegment

### 1.3. Định nghĩa ComObjects

**Ví dụ:**

```xml
<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" Name="inputOnOff1" 
           Text="DI1 Input" Number="1" 
           ObjectSize="1 Bit" 
           ReadFlag="Enabled" WriteFlag="Disabled" 
           CommunicationFlag="Enabled" TransmitFlag="Enabled" 
           DatapointType="DPST-1-1" />
```

**Kết quả:**
- ComObjects được định nghĩa trong XML
- Sẽ được tạo trong GroupObjectTable khi nạp vào thiết bị

---

## BƯỚC 2: NẠP FILE KNXPROD VÀO ETS

### 2.1. Import vào ETS

1. **Mở ETS (Engineering Tool Software)**
2. **Import file `.knxprod`:**
   - File → Import → Product Database
   - Chọn file `H8I8O.knxprod`
   - ETS đọc và parse XML files

### 2.2. ETS Parse XML Files

ETS đọc các file:
- `knx_master.xml` → Thông tin manufacturer
- `Catalog.xml` → Catalog items
- `Hardware.xml` → Hardware information
- `M-00FA_A-07E7-01-A46D.xml` → Application Program với Parameters và ComObjects

### 2.3. ETS Hiển thị trong Catalog

- Product "H8I8O" xuất hiện trong catalog
- Có thể kéo thả vào project
- Parameters hiển thị trong Parameter window

---

## BƯỚC 3: CẤU HÌNH TRONG ETS

### 3.1. Thêm Device vào Project

1. **Kéo thả H8I8O vào topology**
2. **Cấu hình Individual Address:** Ví dụ: 1.1.1
3. **Cấu hình Parameters:**
   - ProgButton = DI1
   - ProgLED = DO1
   - DI1 Mode = Input
   - DI2 Mode = Input
   - DO1 Mode = Output (default: 0)
   - ...

### 3.2. Link ComObjects với Group Addresses

1. **Mở Group Address window**
2. **Link ComObjects:**
   - `DI1 Input` → Group Address 1/1/1
   - `DO1 Output` → Group Address 1/1/2
   - `DO1 Output Status` → Group Address 1/1/3
   - ...

### 3.3. Download vào Thiết bị

1. **Chọn device trong topology**
2. **Click "Download"**
3. **ETS tạo Load Procedure dựa trên XML:**
   ```xml
   <LoadProcedure MergeId="2">
     <LdCtrlRelSegment AppliesTo="full" LsmIdx="4" Size="20" Mode="1" Fill="0" />
     <LdCtrlRelSegment AppliesTo="par" LsmIdx="4" Size="20" Mode="0" Fill="0" />
   </LoadProcedure>
   
   <LoadProcedure MergeId="4">
     <LdCtrlWriteRelMem AppliesTo="full,par" ObjIdx="4" Offset="0" Size="20" Verify="true" />
   </LoadProcedure>
   ```

---

## BƯỚC 4: THIẾT BỊ NHẬN VÀ XỬ LÝ LOAD PROCEDURE

### 4.1. KNX Stack Nhận Load Procedure

**Trong STM32 (knx-h8i8o.ino):**

```cpp
void setup()
{
    // Đọc address table, association table, groupobject table và parameters từ EEPROM
    knx.readMemory();
    
    // ...
}
```

**Quy trình trong stack:**

1. **KNX Stack nhận telegram từ ETS**
2. **Parse Load Procedure:**
   - Nhận `LdCtrlRelSegment` → Tạo segment trong RAM
   - Nhận `LdCtrlWriteRelMem` → Ghi parameters vào segment

### 4.2. Lưu Parameters vào Memory

**Trong stack (memory.cpp):**

```cpp
void Memory::writeMemory()
{
    // Lưu metadata
    bufferPos = pushWord(_deviceObject.apiVersion, bufferPos);
    bufferPos = pushWord(_deviceObject.manufacturerId(), bufferPos);
    bufferPos = pushByteArray(_deviceObject.hardwareType(), LEN_HARDWARE_TYPE, bufferPos);
    bufferPos = pushWord(_deviceObject.version(), bufferPos);
    
    // Lưu SaveRestores (bao gồm Parameters)
    for (int i = 0; i < _saveCount; i++)
    {
        bufferPos = _saveRestores[i]->save(buffer);
        flashPos = _platform.writeNonVolatileMemory(flashPos, buffer, bufferPos - buffer);
    }
    
    // Lưu TableObjects (Address Table, Association Table, GroupObjectTable)
    for (int i = 0; i < _tableObjCount; i++)
    {
        bufferPos = _tableObjects[i]->save(buffer);
        flashPos = _platform.writeNonVolatileMemory(flashPos, buffer, bufferPos - buffer);
    }
    
    _platform.commitNonVolatileMemory();
}
```

**Cấu trúc trong Flash/EEPROM:**

```
Flash Address 0x0000:
  [Metadata: 8 bytes]
    - API Version (2 bytes)
    - Manufacturer ID (2 bytes)
    - Hardware Type (6 bytes)
    - Version (2 bytes)
  
  [Parameters: 20 bytes]
    Offset 0:  ProgButton (1 byte)
    Offset 1:  ProgLED (1 byte)
    Offset 2:  DI1 Mode (1 byte)
    Offset 3:  DI2 Mode (1 byte)
    ...
    Offset 19: DOAUX Mode (1 byte)
  
  [Address Table: variable size]
    - Số lượng entries
    - Các entries (Group Address → ASAP mapping)
  
  [Association Table: variable size]
    - Số lượng entries
    - Các entries (Group Address → ComObject mapping)
  
  [GroupObjectTable: variable size]
    - Số lượng ComObjects
    - Cấu hình từng ComObject:
      * ASAP (Application Service Access Point)
      * Data Type
      * Flags (Read, Write, Communication, Transmit, Update)
      * Group Addresses
```

### 4.3. Lưu ComObjects vào GroupObjectTable

**Trong stack (group_object_table_object.cpp):**

```cpp
bool GroupObjectTableObject::initGroupObjects()
{
    uint16_t goCount = ntohs(_tableData[0]);
    
    _groupObjects = new GroupObject[goCount];
    _groupObjectCount = goCount;
    
    for (uint16_t asap = 1; asap <= goCount; asap++)
    {
        GroupObject& go = _groupObjects[asap - 1];
        go._asap = asap;
        go._table = this;
        
        go._dataLength = go.goSize();
        size_t sizeInMemory = go.sizeInMemory();
        go._data = new uint8_t[sizeInMemory];
        memset(go._data, 0, sizeInMemory);
        
        if (go.valueReadOnInit())
            go.requestObjectRead();
    }
    
    return true;
}
```

**Cấu trúc GroupObjectTable trong Memory:**

```
GroupObjectTable:
  [Header: 2 bytes]
    - Entry Count (số lượng ComObjects)
  
  [ComObject 1: variable size]
    - ASAP = 1
    - Data Type = DPT_Switch (1 bit)
    - Flags = Read|Communication|Transmit
    - Group Addresses = [1/1/1]
    - Value = 0
  
  [ComObject 2: variable size]
    - ASAP = 2
    - Data Type = DPT_Switch (1 bit)
    - Flags = Write|Communication
    - Group Addresses = [1/1/2]
    - Value = 0
  
  ...
```

### 4.4. Commit vào Flash/EEPROM

**Trong STM32 Platform (stm32_platform.cpp):**

```cpp
void Stm32Platform::commitToEeprom()
{
    if (_eepromPtr == nullptr || _eepromSize == 0)
        return;
    
    // Ghi từ buffer vào EEPROM
    for (uint16_t i = 0; i < _eepromSize; ++i)
        eeprom_buffered_write_byte(i, _eepromPtr[i]);
    
    // Commit vào flash
    HAL_FLASH_Unlock();
    eeprom_buffer_flush();
}
```

**Kết quả:**
- ✅ Parameters được lưu vào flash tại offsets tương ứng
- ✅ Address Table được lưu
- ✅ Association Table được lưu
- ✅ GroupObjectTable được lưu với tất cả ComObjects

---

## BƯỚC 5: KHỞI ĐỘNG VÀ ĐỌC TỪ FLASH

### 5.1. Khi STM32 Khởi động

**Trong setup() (knx-h8i8o.ino):**

```cpp
void setup()
{
    // Bước 1: Đọc từ flash/EEPROM
    knx.readMemory();
    
    // Bước 2: Kiểm tra đã được cấu hình chưa
    if (knx.configured())
    {
        // Bước 3: Đọc parameters
        uint8_t progIn = knx.paramByte(0);  // Programming input
        uint8_t progLed = knx.paramByte(1); // Programming LED
        
        // Bước 4: Cấu hình GPIO dựa trên parameters
        for(uint8_t i = 0; i < NUMIOS; i++){
            config_t config = (config_t) knx.paramByte(i + 2);
            
            switch(config){
                case CONFIG_IN:
                    pinMode(pinTbl[i], INPUT_PULLUP);
                    if(progIn == i + 1){
                        knx.buttonPin(pinTbl[i]);
                    }else{
                        goInputOnOff(i).dataPointType(DPT_Switch);
                        attachInterrupt(digitalPinToInterrupt(pinTbl[i]), 
                                       inCbTbl[i], CHANGE);
                    }
                    break;
                case CONFIG_OUT:
                    pinMode(pinTbl[i], OUTPUT);
                    val[i] = 0;
                    digitalWrite(pinTbl[i], val[i]);
                    if(progLed == i + 1){
                        knx.ledPin(pinTbl[i]);
                    }else{
                        goOutputOnOff(i).dataPointType(DPT_Switch);
                        goOutputOnOff(i).callback(outOnOff);
                        goOutputOnOffStatus(i).dataPointType(DPT_Switch);
                    }
                    break;
                // ...
            }
        }
    }
    
    // Bước 5: Khởi động KNX stack
    knx.start();
}
```

### 5.2. Quy trình readMemory() trong Stack

**Trong stack (memory.cpp):**

```cpp
void Memory::readMemory()
{
    // Bước 1: Lấy địa chỉ flash
    uint8_t* flashStart = _platform.getNonVolatileMemoryStart();
    size_t flashSize = _platform.getNonVolatileMemorySize();
    
    // Bước 2: Đọc metadata
    uint16_t apiVersion = 0;
    const uint8_t* buffer = popWord(apiVersion, flashStart);
    
    uint16_t manufacturerId = 0;
    buffer = popWord(manufacturerId, buffer);
    
    uint8_t hardwareType[LEN_HARDWARE_TYPE] = {0};
    buffer = popByteArray(hardwareType, LEN_HARDWARE_TYPE, buffer);
    
    uint16_t version = 0;
    buffer = popWord(version, buffer);
    
    // Bước 3: Kiểm tra version compatibility
    VersionCheckResult versionCheck = FlashAllInvalid;
    if (_deviceObject.apiVersion == apiVersion)
    {
        if (_deviceObject.manufacturerId() == manufacturerId &&
            memcmp(_deviceObject.hardwareType(), hardwareType, LEN_HARDWARE_TYPE) == 0)
        {
            if (_deviceObject.version() == version)
            {
                versionCheck = FlashValid;
            }
            else
            {
                versionCheck = FlashTablesInvalid;
            }
        }
    }
    
    // Bước 4: Restore SaveRestores (Parameters)
    for (int i = 0; i < _saveCount; i++)
    {
        buffer = _saveRestores[i]->restore(buffer);
    }
    
    // Bước 5: Restore TableObjects (Address Table, Association Table, GroupObjectTable)
    for (int i = 0; i < _tableObjCount; i++)
    {
        buffer = _tableObjects[i]->restore(buffer);
        uint16_t memorySize = 0;
        buffer = popWord(memorySize, buffer);
        
        if (memorySize == 0)
            continue;
        
        addNewUsedBlock(_tableObjects[i]->_data, memorySize);
    }
}
```

### 5.3. Restore GroupObjectTable

**Trong stack (group_object_table_object.cpp):**

```cpp
const uint8_t* GroupObjectTableObject::restore(const uint8_t* buffer)
{
    buffer = TableObject::restore(buffer);
    
    _tableData = (uint16_t*)data();
    initGroupObjects();  // Tạo GroupObject instances từ data
    
    return buffer;
}

bool GroupObjectTableObject::initGroupObjects()
{
    uint16_t goCount = ntohs(_tableData[0]);
    
    _groupObjects = new GroupObject[goCount];
    _groupObjectCount = goCount;
    
    for (uint16_t asap = 1; asap <= goCount; asap++)
    {
        GroupObject& go = _groupObjects[asap - 1];
        go._asap = asap;
        go._table = this;
        
        go._dataLength = go.goSize();
        size_t sizeInMemory = go.sizeInMemory();
        go._data = new uint8_t[sizeInMemory];
        memset(go._data, 0, sizeInMemory);
        
        if (go.valueReadOnInit())
            go.requestObjectRead();
    }
    
    return true;
}
```

**Kết quả:**
- ✅ Parameters được đọc từ flash vào RAM
- ✅ Address Table được restore
- ✅ Association Table được restore
- ✅ GroupObjectTable được restore với tất cả ComObjects trong RAM

---

## BƯỚC 6: SỬ DỤNG TRONG ỨNG DỤNG

### 6.1. Đọc Parameters

**Trong code (knx-h8i8o.ino):**

```cpp
// Đọc parameter tại offset 0 (ProgButton)
uint8_t progIn = knx.paramByte(0);

// Đọc parameter tại offset 2 (DI1 Mode)
config_t di1Mode = (config_t) knx.paramByte(2);

// Đọc parameter bit (ví dụ: bit 0 tại offset 1)
bool ledEnabled = knx.paramBit(1, 0);
```

**Trong stack (knx_facade.h):**

```cpp
uint8_t paramByte(uint32_t addr)
{
    if (!_bau.configured())
        return 0;
    
    return _bau.parameters().getByte(addr);
}

bool paramBit(uint32_t addr, uint8_t shift)
{
    if (!_bau.configured())
        return 0;
    
    return (bool) ((_bau.parameters().getByte(addr) >> (7 - shift)) & 0x01);
}
```

### 6.2. Sử dụng ComObjects (GroupObjects)

**Trong code (knx-h8i8o.ino):**

```cpp
// Lấy GroupObject theo ASAP
GroupObject& go = knx.getGroupObject(1);  // ASAP = 1

// Đọc giá trị
bool value = go.value();

// Ghi giá trị
go.value(true);

// Đăng ký callback khi có update
goOutputOnOff(0).callback(outOnOff);

void outOnOff(GroupObject& go)
{
    uint8_t pin = go.asap() - 1 - NUMIOS;
    val[pin] = go.value();
    val[pin] &= 1;
    digitalWrite(pinTbl[pin], val[pin]);
    goOutputOnOffStatus(pin).value(val[pin]);
}
```

**Trong stack (group_object.h):**

```cpp
class GroupObject
{
    uint16_t _asap;              // Application Service Access Point
    GroupObjectTableObject* _table;
    uint8_t* _data;              // Data buffer
    uint8_t _dataLength;         // Data length
    
    // Flags từ ETS
    bool readEnable();
    bool writeEnable();
    bool communicationEnable();
    bool transmitEnable();
    bool responseUpdateEnable();
    
    // Giá trị
    uint8_t* valueRef();
    bool value();
    void value(bool v);
    
    // Callback
    GroupObjectUpdatedHandler callback();
    void callback(GroupObjectUpdatedHandler handler);
};
```

### 6.3. Xử lý Telegram từ Bus

**Trong stack (bau_systemB_device.cpp):**

```cpp
void BauSystemBDevice::updateGroupObject(GroupObject& go, uint8_t* data, uint8_t length)
{
    uint8_t* goData = go.valueRef();
    
    if (length != go.valueSize())
    {
        go.commFlag(Error);
        return;
    }
    
    // Copy data vào GroupObject
    memcpy(goData, data, length);
    
    if (go.commFlag() != WriteRequest)
    {
        go.commFlag(Updated);
        
        // Gọi callback nếu có
        GroupObjectUpdatedHandler handler = go.callback();
        if (handler)
            handler(go);
    }
    else
    {
        go.commFlag(Updated);
    }
}
```

**Quy trình:**
1. **KNX Stack nhận telegram** từ bus
2. **Parse telegram:**
   - Đọc Group Address
   - Tìm trong Address Table → ASAP
   - Tìm trong Association Table → ComObject
3. **Update GroupObject:**
   - Copy data vào `_data` buffer
   - Set flag = Updated
   - Gọi callback nếu có
4. **Application code xử lý:**
   - Callback được gọi
   - Đọc giá trị từ GroupObject
   - Áp dụng vào hardware (GPIO, PWM, etc.)

### 6.4. Gửi Telegram lên Bus

**Trong code (knx-h8i8o.ino):**

```cpp
// Gửi giá trị lên bus
goInputOnOff(0).value(true);  // Tự động gửi telegram

// Hoặc gửi trực tiếp
goInputOnOff(0).objectWritten();
```

**Trong stack:**
1. **Application code gọi `value()` hoặc `objectWritten()`**
2. **Stack kiểm tra flags:**
   - `transmitEnable()` → Cho phép gửi
   - `communicationEnable()` → Cho phép communication
3. **Stack tạo telegram:**
   - Lấy Group Address từ Association Table
   - Tạo Group Value Write telegram
   - Gửi lên bus qua TP-UART

---

## BƯỚC 7: VÒNG ĐỜI HOÀN CHỈNH

### 7.1. Sơ đồ Quy trình

```
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 1: TẠO KNXPROD                                        │
│ Kaenx Creator → H8I8O.knxprod + XML files                  │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 2: IMPORT VÀO ETS                                    │
│ ETS parse XML → Hiển thị trong Catalog                     │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 3: CẤU HÌNH TRONG ETS                                 │
│ - Set Parameters                                            │
│ - Link ComObjects với Group Addresses                      │
│ - Download vào thiết bị                                     │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 4: THIẾT BỊ NHẬN LOAD PROCEDURE                       │
│ KNX Stack:                                                  │
│ - Parse Load Procedure                                      │
│ - Ghi Parameters vào RAM                                    │
│ - Ghi Address Table, Association Table, GroupObjectTable    │
│ - Commit vào Flash/EEPROM                                  │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 5: KHỞI ĐỘNG VÀ ĐỌC TỪ FLASH                          │
│ STM32:                                                      │
│ - knx.readMemory()                                         │
│ - Restore Parameters từ flash                              │
│ - Restore Tables từ flash                                  │
│ - Tạo GroupObject instances trong RAM                      │
│ - Cấu hình GPIO dựa trên Parameters                        │
└─────────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────────┐
│ BƯỚC 6: SỬ DỤNG                                            │
│ Application Code:                                           │
│ - Đọc Parameters: knx.paramByte(offset)                    │
│ - Sử dụng ComObjects: knx.getGroupObject(asap)             │
│ - Xử lý callbacks khi có telegram                          │
│ - Gửi giá trị lên bus                                      │
└─────────────────────────────────────────────────────────────┘
```

### 7.2. Cấu trúc Memory trong Flash/EEPROM

```
Flash/EEPROM Layout (STM32):

┌─────────────────────────────────────────┐
│ Metadata (8 bytes)                      │
│ - API Version (2 bytes)                 │
│ - Manufacturer ID (2 bytes)            │
│ - Hardware Type (6 bytes)              │
│ - Version (2 bytes)                     │
├─────────────────────────────────────────┤
│ Parameters (20 bytes)                   │
│ Offset 0:  ProgButton (1 byte)          │
│ Offset 1:  ProgLED (1 byte)             │
│ Offset 2:  DI1 Mode (1 byte)           │
│ Offset 3:  DI2 Mode (1 byte)            │
│ ...                                     │
│ Offset 19: DOAUX Mode (1 byte)          │
├─────────────────────────────────────────┤
│ Address Table (variable)                 │
│ - Entry Count (2 bytes)                 │
│ - Entries: Group Address → ASAP         │
├─────────────────────────────────────────┤
│ Association Table (variable)             │
│ - Entry Count (2 bytes)                  │
│ - Entries: Group Address → ComObject   │
├─────────────────────────────────────────┤
│ GroupObjectTable (variable)              │
│ - Entry Count (2 bytes)                  │
│ - ComObject 1: ASAP, Flags, Data Type   │
│ - ComObject 2: ASAP, Flags, Data Type   │
│ ...                                     │
└─────────────────────────────────────────┘
```

### 7.3. Cấu trúc Memory trong RAM

```
RAM Layout (Runtime):

┌─────────────────────────────────────────┐
│ Parameters Buffer (20 bytes)             │
│ - Đọc từ flash khi khởi động            │
│ - Có thể đọc bằng knx.paramByte(offset) │
├─────────────────────────────────────────┤
│ Address Table (RAM)                      │
│ - Đọc từ flash khi khởi động            │
│ - Dùng để map Group Address → ASAP      │
├─────────────────────────────────────────┤
│ Association Table (RAM)                  │
│ - Đọc từ flash khi khởi động            │
│ - Dùng để map Group Address → ComObject │
├─────────────────────────────────────────┤
│ GroupObjectTable (RAM)                   │
│ - GroupObject[0]: ASAP=1, _data buffer  │
│ - GroupObject[1]: ASAP=2, _data buffer  │
│ - ...                                   │
│ - Mỗi GroupObject có:                    │
│   * _asap: Application Service Access   │
│   * _data: Buffer chứa giá trị          │
│   * _dataLength: Kích thước data        │
│   * Flags: Read, Write, Communication   │
│   * Callback: Handler khi có update     │
└─────────────────────────────────────────┘
```

---

## TÓM TẮT QUY TRÌNH

### 1. **Tạo knxprod:**
   - Kaenx Creator tạo file `.knxprod` và XML
   - Parameters được map với offsets
   - ComObjects được định nghĩa

### 2. **Import vào ETS:**
   - ETS parse XML files
   - Hiển thị trong Catalog

### 3. **Cấu hình trong ETS:**
   - Set Parameters
   - Link ComObjects với Group Addresses
   - Download vào thiết bị

### 4. **Thiết bị nhận và lưu:**
   - KNX Stack nhận Load Procedure
   - Ghi Parameters vào RAM
   - Ghi Tables vào RAM
   - Commit vào Flash/EEPROM

### 5. **Khởi động và đọc:**
   - `knx.readMemory()` đọc từ flash
   - Restore Parameters vào RAM
   - Restore Tables vào RAM
   - Tạo GroupObject instances

### 6. **Sử dụng:**
   - Đọc Parameters: `knx.paramByte(offset)`
   - Sử dụng ComObjects: `knx.getGroupObject(asap)`
   - Xử lý callbacks khi có telegram
   - Gửi giá trị lên bus

---

**Kết luận:** Quy trình hoàn chỉnh từ knxprod → ETS → STM32 → Stack → Sử dụng đã được mô tả chi tiết ở trên. Parameters và ComObjects được lưu trong flash/EEPROM và được restore vào RAM khi khởi động để sử dụng trong runtime.

