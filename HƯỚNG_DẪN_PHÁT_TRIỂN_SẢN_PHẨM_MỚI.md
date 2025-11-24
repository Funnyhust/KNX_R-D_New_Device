# HƯỚNG DẪN PHÁT TRIỂN SẢN PHẨM MỚI VỚI KNX STACK

## Tổng quan

Khi đã có **KNX stack sẵn**, để phát triển sản phẩm mới, bạn chỉ cần:
1. ✅ **Tạo file `.knxprod`** bằng Kaenx Creator
2. ✅ **Sửa tầng ứng dụng** (application layer) trong example để **khớp** với file knxprod

**KHÔNG CẦN:**
- ❌ Sửa KNX stack (đã hoàn chỉnh)
- ❌ Hiểu chi tiết về KNX protocol
- ❌ Viết code cho Address Table, Association Table, GroupObjectTable (stack tự quản lý)

---

## BƯỚC 1: TẠO FILE KNXPROD

### 1.1. Tạo Application Program trong Kaenx Creator

1. **Mở Kaenx Creator**
2. **Tạo Application Program:**
   - Application Number: (ví dụ: 2023)
   - Application Version: 1
   - Mask Version: MV-07B0 (hoặc phù hợp)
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

**Ghi chú quan trọng:**
- ✅ **Offset** trong XML = **Offset** trong code
- ✅ Parameter tại Offset 0 → `knx.paramByte(0)`
- ✅ Parameter tại Offset 2 → `knx.paramByte(2)`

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

**Ghi chú quan trọng:**
- ✅ **Number** trong XML = **ASAP** (Application Service Access Point)
- ✅ ComObject Number="1" → `knx.getGroupObject(1)`
- ✅ ComObject Number="2" → `knx.getGroupObject(2)`

### 1.4. Export file `.knxprod`

- File → Export → Product Database
- Lưu file `.knxprod`

---

## BƯỚC 2: SỬA TẦNG ỨNG DỤNG (APPLICATION LAYER)

### 2.1. Copy Example

1. **Copy folder example** (ví dụ: `knx-h8i8o`)
2. **Đổi tên** thành tên sản phẩm mới
3. **Sửa file `.ino`** để khớp với knxprod

### 2.2. Mapping Parameters

**Quy tắc: Offset trong XML = Offset trong code**

**Ví dụ từ knx-h8i8o.ino:**

```cpp
// XML: Parameter tại Offset="0" → Code: paramByte(0)
uint8_t progIn = knx.paramByte(0);  // Programming input

// XML: Parameter tại Offset="1" → Code: paramByte(1)
uint8_t progLed = knx.paramByte(1);  // Programming LED

// XML: Parameter tại Offset="2" → Code: paramByte(2)
config_t di1Mode = (config_t) knx.paramByte(2);  // DI1 Mode

// XML: Parameter tại Offset="3" → Code: paramByte(3)
config_t di2Mode = (config_t) knx.paramByte(3);  // DI2 Mode
```

**Checklist:**
- ✅ Kiểm tra tất cả Parameters trong XML có offsets
- ✅ Đảm bảo code đọc đúng offsets
- ✅ Kiểm tra kiểu dữ liệu (byte, word, int, float, bit)

### 2.3. Mapping ComObjects

**Quy tắc: Number trong XML = ASAP trong code**

**Ví dụ từ knx-h8i8o.ino:**

```cpp
// XML: ComObject Number="1" → Code: getGroupObject(1)
#define goInputOnOff(i) knx.getGroupObject(i + 1)

// XML: ComObject Number="19" (1 + 18) → Code: getGroupObject(19)
#define goOutputOnOff(i) knx.getGroupObject(i + 1 + NUMIOS)

// XML: ComObject Number="37" (1 + 18*2) → Code: getGroupObject(37)
#define goOutputScaling(i) knx.getGroupObject(i + 1 + NUMIOS * 2)
```

**Ví dụ cụ thể:**

```cpp
// Trong XML:
// <ComObject Number="1" Name="inputOnOff1" Text="DI1 Input" ... />
// <ComObject Number="2" Name="inputOnOff2" Text="DI2 Input" ... />
// <ComObject Number="19" Name="outputOnOff1" Text="DO1 Output" ... />

// Trong code:
GroupObject& di1Input = knx.getGroupObject(1);   // Khớp với Number="1"
GroupObject& di2Input = knx.getGroupObject(2);   // Khớp với Number="2"
GroupObject& do1Output = knx.getGroupObject(19); // Khớp với Number="19"
```

**Checklist:**
- ✅ Kiểm tra tất cả ComObjects trong XML có Numbers
- ✅ Đảm bảo code truy cập đúng ASAP (Number)
- ✅ Kiểm tra DataPointType khớp với code

### 2.4. Cấu hình Hardware dựa trên Parameters

**Ví dụ từ knx-h8i8o.ino:**

```cpp
void setup()
{
    knx.readMemory();
    
    if (knx.configured())
    {
        // Đọc parameters
        uint8_t progIn = knx.paramByte(0);
        uint8_t progLed = knx.paramByte(1);
        
        // Cấu hình GPIO dựa trên parameters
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
    
    knx.start();
}
```

**Checklist:**
- ✅ Đọc tất cả parameters cần thiết
- ✅ Map parameters với hardware (GPIO, sensors, actuators)
- ✅ Cấu hình đúng chế độ hoạt động

### 2.5. Xử lý ComObjects

**Ví dụ từ knx-h8i8o.ino:**

```cpp
// Callback khi có telegram từ bus
void outOnOff(GroupObject& go)
{
    // Tính pin từ ASAP
    uint8_t pin = go.asap() - 1 - NUMIOS;
    
    // Đọc giá trị từ ComObject
    val[pin] = go.value();
    val[pin] &= 1;
    
    // Áp dụng vào hardware
    digitalWrite(pinTbl[pin], val[pin]);
    
    // Gửi status lên bus
    goOutputOnOffStatus(pin).value(val[pin]);
}

// Đăng ký callback
goOutputOnOff(i).callback(outOnOff);
```

**Checklist:**
- ✅ Đăng ký callback cho các ComObjects cần xử lý
- ✅ Xử lý đúng DataPointType
- ✅ Gửi status lên bus nếu cần

---

## BƯỚC 3: CHECKLIST ĐỂ ĐẢM BẢO KHỚP

### 3.1. Parameters

| Kiểm tra | XML | Code | Ghi chú |
|----------|-----|------|---------|
| **Offset 0** | `<Parameter ... Offset="0" ...>` | `knx.paramByte(0)` | Phải khớp |
| **Offset 1** | `<Parameter ... Offset="1" ...>` | `knx.paramByte(1)` | Phải khớp |
| **Kiểu dữ liệu** | `SizeInBit="8"` | `paramByte()` | Phải khớp |
| **Kiểu dữ liệu** | `SizeInBit="16"` | `paramWord()` | Phải khớp |
| **Kiểu dữ liệu** | `SizeInBit="1"` | `paramBit(offset, bit)` | Phải khớp |

### 3.2. ComObjects

| Kiểm tra | XML | Code | Ghi chú |
|----------|-----|------|---------|
| **Number 1** | `<ComObject Number="1" ...>` | `knx.getGroupObject(1)` | Phải khớp |
| **Number 2** | `<ComObject Number="2" ...>` | `knx.getGroupObject(2)` | Phải khớp |
| **DataPointType** | `DatapointType="DPST-1-1"` | `dataPointType(DPT_Switch)` | Phải khớp |
| **Flags** | `ReadFlag="Enabled"` | `readEnable()` | Phải khớp |
| **Flags** | `WriteFlag="Enabled"` | `writeEnable()` | Phải khớp |

### 3.3. Cấu trúc Memory

| Kiểm tra | XML | Code | Ghi chú |
|----------|-----|------|---------|
| **Size** | `<RelativeSegment Size="20" ...>` | Parameters = 20 bytes | Phải khớp |
| **LoadProcedureStyle** | `LoadProcedureStyle="MergedProcedure"` | Stack tự xử lý | OK |

---

## BƯỚC 4: VÍ DỤ CỤ THỂ - H8I8O

### 4.1. Mapping Parameters

**Trong XML (knx-h8i8o.xml):**
```xml
<Parameter Offset="0" Name="ProgButton" ... />
<Parameter Offset="1" Name="ProgLED" ... />
<Parameter Offset="2" Name="DI1" ... />
<Parameter Offset="3" Name="DI2" ... />
```

**Trong Code (knx-h8i8o.ino):**
```cpp
uint8_t progIn = knx.paramByte(0);   // ✅ Khớp Offset="0"
uint8_t progLed = knx.paramByte(1);  // ✅ Khớp Offset="1"
config_t di1 = (config_t) knx.paramByte(2); // ✅ Khớp Offset="2"
config_t di2 = (config_t) knx.paramByte(3); // ✅ Khớp Offset="3"
```

### 4.2. Mapping ComObjects

**Trong XML:**
```xml
<ComObject Number="1" Name="inputOnOff1" ... />   <!-- DI1 Input -->
<ComObject Number="2" Name="inputOnOff2" ... />   <!-- DI2 Input -->
<ComObject Number="19" Name="outputOnOff1" ... /> <!-- DO1 Output -->
```

**Trong Code:**
```cpp
// Macro để dễ truy cập
#define goInputOnOff(i) knx.getGroupObject(i + 1)        // i=0 → ASAP=1 ✅
#define goOutputOnOff(i) knx.getGroupObject(i + 1 + NUMIOS) // i=0 → ASAP=19 ✅

// Sử dụng
goInputOnOff(0).dataPointType(DPT_Switch);   // ✅ Khớp Number="1"
goOutputOnOff(0).dataPointType(DPT_Switch);   // ✅ Khớp Number="19"
```

### 4.3. Callback Mapping

**Trong Code:**
```cpp
void outOnOff(GroupObject& go)
{
    // Tính pin từ ASAP
    // ASAP 19 = DO1 Output → pin = 19 - 1 - 18 = 0 ✅
    uint8_t pin = go.asap() - 1 - NUMIOS;
    
    // Xử lý
    val[pin] = go.value();
    digitalWrite(pinTbl[pin], val[pin]);
}

// Đăng ký callback
goOutputOnOff(0).callback(outOnOff);  // ✅ Callback cho ASAP 19
```

---

## BƯỚC 5: CÁC ĐIỂM CẦN CHÚ Ý

### 5.1. ⚠️ Offset phải khớp chính xác

**SAI:**
```cpp
// XML: Offset="2"
// Code: paramByte(3)  ❌ SAI!
```

**ĐÚNG:**
```cpp
// XML: Offset="2"
// Code: paramByte(2)  ✅ ĐÚNG!
```

### 5.2. ⚠️ ASAP (Number) phải khớp chính xác

**SAI:**
```cpp
// XML: Number="1"
// Code: getGroupObject(2)  ❌ SAI!
```

**ĐÚNG:**
```cpp
// XML: Number="1"
// Code: getGroupObject(1)  ✅ ĐÚNG!
```

### 5.3. ⚠️ DataPointType phải khớp

**SAI:**
```xml
<!-- XML: DatapointType="DPST-1-1" -->
```
```cpp
// Code: dataPointType(DPT_Scaling)  ❌ SAI!
```

**ĐÚNG:**
```xml
<!-- XML: DatapointType="DPST-1-1" -->
```
```cpp
// Code: dataPointType(DPT_Switch)  ✅ ĐÚNG!
```

### 5.4. ⚠️ Size của Parameters phải khớp

**SAI:**
```xml
<!-- XML: RelativeSegment Size="20" -->
```
```cpp
// Code: Đọc 25 parameters  ❌ SAI!
```

**ĐÚNG:**
```xml
<!-- XML: RelativeSegment Size="20" -->
```
```cpp
// Code: Đọc 20 parameters (0-19)  ✅ ĐÚNG!
```

### 5.5. ⚠️ LoadProcedureStyle phải đúng

- ✅ **MergedProcedure** → Stack tự quản lý (đơn giản)
- ⚠️ **ProductProcedure** → Cần quản lý địa chỉ tuyệt đối (phức tạp)

**Khuyến nghị:** Dùng **MergedProcedure** cho sản phẩm mới

---

## BƯỚC 6: QUY TRÌNH PHÁT TRIỂN

### 6.1. Workflow

```
1. Tạo file .knxprod bằng Kaenx Creator
   ↓
2. Copy example và đổi tên
   ↓
3. Sửa code để khớp với knxprod:
   - Mapping Parameters (offsets)
   - Mapping ComObjects (ASAP numbers)
   - Cấu hình hardware
   - Xử lý callbacks
   ↓
4. Compile và test
   ↓
5. Import knxprod vào ETS
   ↓
6. Download vào thiết bị và test
```

### 6.2. Checklist Trước Khi Test

- [ ] Tất cả Parameters có offsets khớp với code
- [ ] Tất cả ComObjects có Numbers khớp với code
- [ ] DataPointTypes khớp
- [ ] Size của Parameters khớp
- [ ] LoadProcedureStyle = MergedProcedure
- [ ] Code đọc đúng số lượng parameters
- [ ] Code truy cập đúng số lượng ComObjects
- [ ] Callbacks được đăng ký đúng
- [ ] Hardware được cấu hình đúng

---

## KẾT LUẬN

**Đúng vậy!** Khi đã có KNX stack:

1. ✅ **Chỉ cần tạo file `.knxprod`** bằng Kaenx Creator
2. ✅ **Chỉ cần sửa tầng ứng dụng** (application layer) để khớp với knxprod
3. ✅ **Stack tự quản lý** Address Table, Association Table, GroupObjectTable
4. ✅ **Stack tự xử lý** Load Procedure, Memory management, Telegram handling

**Quan trọng nhất:**
- ✅ **Parameters:** Offset trong XML = Offset trong code
- ✅ **ComObjects:** Number trong XML = ASAP trong code
- ✅ **DataPointType:** Phải khớp giữa XML và code

**Bạn không cần:**
- ❌ Hiểu chi tiết về KNX protocol
- ❌ Sửa KNX stack
- ❌ Quản lý memory thủ công
- ❌ Xử lý telegram protocol

**Đây là sức mạnh của KNX stack - bạn chỉ cần tập trung vào logic ứng dụng!**

