# ID VÀ REFERENCE TRONG KNXPROD - CÁCH ETS SỬ DỤNG

## Tổng quan

Trong file `.knxprod`, mỗi Parameter và ComObject đều có **ID duy nhất**. Tuy nhiên, khi nạp vào thiết bị, **ID không được truyền vào thiết bị**. Chỉ có **Offset** (cho Parameters) và **Number/ASAP** (cho ComObjects) được sử dụng.

---

## 1. CẤU TRÚC ID TRONG XML

### 1.1. Parameter ID

**Trong XML:**
```xml
<Parameter Id="M-00FA_A-07E7-01-A46D_P-1" Name="ProgButton" 
           ParameterType="M-00FA_A-07E7-01-A46D_PT-Pin" Value="0">
  <Memory CodeSegment="M-00FA_A-07E7-01-A46D_RS-04-00000" 
          Offset="0" BitOffset="0" />
</Parameter>

<Parameter Id="M-00FA_A-07E7-01-A46D_P-3" Name="DI1" 
           ParameterType="M-00FA_A-07E7-01-A46D_PT-Mode" Value="0">
  <Memory CodeSegment="M-00FA_A-07E7-01-A46D_RS-04-00000" 
          Offset="2" BitOffset="0" />
</Parameter>
```

**Cấu trúc ID:**
- `M-00FA` → Manufacturer ID
- `A-07E7-01-A46D` → Application Program ID
- `P-1` → Parameter số 1
- `P-3` → Parameter số 3

### 1.2. ComObject ID

**Trong XML:**
```xml
<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" Name="inputOnOff1" 
           Text="DI1 Input" Number="1" 
           ObjectSize="1 Bit" 
           ReadFlag="Enabled" WriteFlag="Disabled" 
           CommunicationFlag="Enabled" TransmitFlag="Enabled" 
           DatapointType="DPST-1-1" />

<ComObject Id="M-00FA_A-07E7-01-A46D_O-19" Name="outputOnOff1" 
           Text="DO1 Output" Number="19" 
           ObjectSize="1 Bit" 
           ReadFlag="Disabled" WriteFlag="Enabled" 
           CommunicationFlag="Enabled" TransmitFlag="Disabled" 
           DatapointType="DPST-1-1" />
```

**Cấu trúc ID:**
- `M-00FA` → Manufacturer ID
- `A-07E7-01-A46D` → Application Program ID
- `O-1` → ComObject số 1
- `O-19` → ComObject số 19

---

## 2. REFERENCE TRONG XML

### 2.1. ParameterRef

**Trong XML:**
```xml
<ParameterRefs>
  <ParameterRef Id="M-00FA_A-07E7-01-A46D_P-1_R-1" 
                RefId="M-00FA_A-07E7-01-A46D_P-1" />
  <ParameterRef Id="M-00FA_A-07E7-01-A46D_P-3_R-3" 
                RefId="M-00FA_A-07E7-01-A46D_P-3" />
</ParameterRefs>
```

**Giải thích:**
- `ParameterRef` là một **reference** đến `Parameter` gốc
- `RefId="M-00FA_A-07E7-01-A46D_P-1"` → Tham chiếu đến Parameter có ID này
- `Id="M-00FA_A-07E7-01-A46D_P-1_R-1"` → ID của reference (thêm `_R-1`)

### 2.2. ComObjectRef

**Trong XML:**
```xml
<ComObjectRefs>
  <ComObjectRef Id="M-00FA_A-07E7-01-A46D_O-1_R-1" 
                RefId="M-00FA_A-07E7-01-A46D_O-1" />
  <ComObjectRef Id="M-00FA_A-07E7-01-A46D_O-19_R-19" 
                RefId="M-00FA_A-07E7-01-A46D_O-19" />
</ComObjectRefs>
```

**Giải thích:**
- `ComObjectRef` là một **reference** đến `ComObject` gốc
- `RefId="M-00FA_A-07E7-01-A46D_O-1"` → Tham chiếu đến ComObject có ID này
- `Id="M-00FA_A-07E7-01-A46D_O-1_R-1"` → ID của reference (thêm `_R-1`)

### 2.3. ParameterRefRef và ComObjectRefRef

**Trong Dynamic Section:**
```xml
<Dynamic>
  <ChannelIndependentBlock>
    <ParameterBlock Id="M-00FA_A-07E7-01-A46D_PB-1" Name="ParameterPage" 
                    Text="General Configuration">
      <ParameterRefRef RefId="M-00FA_A-07E7-01-A46D_P-1_R-1" />
      <ParameterRefRef RefId="M-00FA_A-07E7-01-A46D_P-2_R-2" />
    </ParameterBlock>
  </ChannelIndependentBlock>
  <Channel Name="DI" Text="DI" Number="1" Id="M-00FA_A-07E7-01-A46D_CH-1">
    <ParameterBlock Id="M-00FA_A-07E7-01-A46D_PB-2" Name="DI" Text="Input Pins">
      <ComObjectRefRef RefId="M-00FA_A-07E7-01-A46D_O-1_R-1" />
      <ComObjectRefRef RefId="M-00FA_A-07E7-01-A46D_O-2_R-2" />
    </ParameterBlock>
  </Channel>
</Dynamic>
```

**Giải thích:**
- `ParameterRefRef` → Reference đến `ParameterRef`
- `ComObjectRefRef` → Reference đến `ComObjectRef`
- Được sử dụng trong Dynamic Section để hiển thị trong ETS UI

---

## 3. ETS SỬ DỤNG ID NHƯ THẾ NÀO?

### 3.1. Khi Import vào ETS

**Quy trình:**
1. **ETS đọc file `.knxprod`**
2. **ETS parse XML files:**
   - Đọc tất cả Parameters với ID
   - Đọc tất cả ComObjects với ID
   - Đọc tất cả References
3. **ETS tạo internal database:**
   - Lưu Parameters với ID để tham chiếu
   - Lưu ComObjects với ID để tham chiếu
   - Map ID với Offset/Number để hiển thị

### 3.2. Khi Hiển thị trong ETS UI

**ETS sử dụng ID để:**
- ✅ **Tham chiếu** Parameters và ComObjects trong UI
- ✅ **Hiển thị** tên và mô tả từ XML
- ✅ **Link** Parameters với ComObjects trong Dynamic Section
- ✅ **Validate** cấu trúc XML

**Ví dụ trong ETS:**
- Parameter window hiển thị: "ProgButton" (từ `Name` trong XML)
- ComObject window hiển thị: "DI1 Input" (từ `Text` trong XML)
- ETS sử dụng ID để biết Parameter nào link với ComObject nào

### 3.3. Khi Download vào Thiết bị

**Quan trọng:** ID **KHÔNG** được truyền vào thiết bị!

**Thay vào đó:**
- ✅ **Parameters:** Chỉ **Offset** được truyền
- ✅ **ComObjects:** Chỉ **Number** (ASAP) được truyền

**Ví dụ:**

**Trong XML:**
```xml
<Parameter Id="M-00FA_A-07E7-01-A46D_P-1" Name="ProgButton" ...>
  <Memory Offset="0" ... />
</Parameter>

<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" Name="inputOnOff1" Number="1" ... />
```

**Khi Download:**
- ETS gửi Parameter tại **Offset=0** (không gửi ID)
- ETS gửi ComObject với **Number=1** (ASAP=1) (không gửi ID)

**Trong thiết bị:**
- Stack lưu Parameter tại Offset 0
- Stack tạo GroupObject với ASAP=1
- **ID không được lưu trong thiết bị!**

---

## 4. SO SÁNH: ID vs OFFSET/NUMBER

### 4.1. Parameters

| Thuộc tính | Trong XML | Trong ETS | Trong Thiết bị |
|------------|-----------|-----------|----------------|
| **ID** | `M-00FA_A-07E7-01-A46D_P-1` | ✅ Dùng để tham chiếu | ❌ Không có |
| **Name** | `ProgButton` | ✅ Hiển thị trong UI | ❌ Không có |
| **Offset** | `0` | ✅ Dùng để download | ✅ Lưu trong memory |
| **Value** | `0` | ✅ Hiển thị và chỉnh sửa | ✅ Lưu tại Offset 0 |

**Kết luận:**
- ID chỉ dùng trong XML/ETS để tham chiếu
- Offset mới là thứ được truyền vào thiết bị

### 4.2. ComObjects

| Thuộc tính | Trong XML | Trong ETS | Trong Thiết bị |
|------------|-----------|-----------|----------------|
| **ID** | `M-00FA_A-07E7-01-A46D_O-1` | ✅ Dùng để tham chiếu | ❌ Không có |
| **Name** | `inputOnOff1` | ✅ Hiển thị trong UI | ❌ Không có |
| **Text** | `DI1 Input` | ✅ Hiển thị trong UI | ❌ Không có |
| **Number** | `1` | ✅ Dùng để download | ✅ Lưu như ASAP |
| **Flags** | `ReadFlag="Enabled"` | ✅ Hiển thị và chỉnh sửa | ✅ Lưu trong GroupObjectTable |

**Kết luận:**
- ID chỉ dùng trong XML/ETS để tham chiếu
- Number (ASAP) mới là thứ được truyền vào thiết bị

---

## 5. TẠI SAO CẦN ID?

### 5.1. Mục đích của ID

**ID được sử dụng để:**
1. ✅ **Tham chiếu** trong XML (References)
2. ✅ **Validate** cấu trúc XML
3. ✅ **Link** Parameters với ComObjects trong Dynamic Section
4. ✅ **Hiển thị** trong ETS UI (ETS dùng ID để tìm Name/Text)

### 5.2. Tại sao không truyền ID vào thiết bị?

**Lý do:**
1. ❌ **Tiết kiệm memory:** ID rất dài (ví dụ: `M-00FA_A-07E7-01-A46D_P-1`)
2. ❌ **Không cần thiết:** Thiết bị chỉ cần Offset/Number để truy cập
3. ❌ **Hiệu suất:** So sánh số (Offset/Number) nhanh hơn so sánh chuỗi (ID)
4. ❌ **Đơn giản:** Stack chỉ cần biết vị trí trong memory, không cần biết ID

---

## 6. VÍ DỤ CỤ THỂ

### 6.1. Quy trình từ XML đến Thiết bị

**Bước 1: Trong XML**
```xml
<Parameter Id="M-00FA_A-07E7-01-A46D_P-1" Name="ProgButton" ...>
  <Memory Offset="0" ... />
</Parameter>

<ComObject Id="M-00FA_A-07E7-01-A46D_O-1" Name="inputOnOff1" Number="1" ... />
```

**Bước 2: ETS Import**
- ETS đọc XML
- ETS tạo internal database với ID
- ETS map ID → Offset/Number

**Bước 3: ETS Hiển thị**
- Parameter window: "ProgButton" (từ Name, tìm bằng ID)
- ComObject window: "DI1 Input" (từ Text, tìm bằng ID)

**Bước 4: ETS Download**
- ETS gửi Parameter tại **Offset=0** (không gửi ID)
- ETS gửi ComObject với **Number=1** (không gửi ID)

**Bước 5: Trong Thiết bị**
- Stack lưu Parameter tại Offset 0
- Stack tạo GroupObject với ASAP=1
- **ID không có trong thiết bị!**

### 6.2. Code trong Firmware

**Trong code:**
```cpp
// Đọc Parameter - dùng OFFSET, không dùng ID
uint8_t progIn = knx.paramByte(0);  // Offset=0, không phải ID!

// Truy cập ComObject - dùng ASAP (Number), không dùng ID
GroupObject& di1Input = knx.getGroupObject(1);  // ASAP=1, không phải ID!
```

**Kết luận:**
- Code chỉ cần biết Offset và ASAP
- ID chỉ dùng trong XML/ETS, không dùng trong firmware

---

## 7. KẾT LUẬN

### 7.1. Tóm tắt

| Thuộc tính | Trong XML | Trong ETS | Trong Thiết bị | Trong Code |
|------------|-----------|-----------|----------------|------------|
| **Parameter ID** | ✅ Có | ✅ Dùng để tham chiếu | ❌ Không có | ❌ Không dùng |
| **Parameter Offset** | ✅ Có | ✅ Dùng để download | ✅ Lưu trong memory | ✅ Dùng để đọc |
| **ComObject ID** | ✅ Có | ✅ Dùng để tham chiếu | ❌ Không có | ❌ Không dùng |
| **ComObject Number** | ✅ Có | ✅ Dùng để download | ✅ Lưu như ASAP | ✅ Dùng để truy cập |

### 7.2. Quy tắc

1. ✅ **ID chỉ dùng trong XML/ETS** để tham chiếu và hiển thị
2. ✅ **Offset/Number được truyền vào thiết bị** khi download
3. ✅ **Code chỉ cần biết Offset và ASAP**, không cần biết ID
4. ✅ **ID không được lưu trong thiết bị** để tiết kiệm memory

### 7.3. Trả lời câu hỏi

**Câu hỏi:** "Vậy tức là mỗi param và ComObject trong file knx đều có id thì khi nạp vào ets nó sẽ mang id đó à?"

**Trả lời:**
- ✅ **Đúng:** Mỗi Parameter và ComObject đều có ID trong XML
- ✅ **Đúng:** Khi nạp vào ETS, ETS sẽ đọc và sử dụng ID để tham chiếu
- ❌ **Sai:** ID **KHÔNG** được truyền vào thiết bị khi download
- ✅ **Đúng:** Chỉ có **Offset** (cho Parameters) và **Number/ASAP** (cho ComObjects) được truyền vào thiết bị

**Tóm lại:**
- ID chỉ dùng trong XML/ETS để tham chiếu và hiển thị
- Khi download vào thiết bị, chỉ có Offset và Number được truyền
- Code trong firmware chỉ cần biết Offset và ASAP, không cần biết ID

