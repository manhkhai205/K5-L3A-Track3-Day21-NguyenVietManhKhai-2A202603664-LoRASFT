# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

- Chỉ tính loss trên đúng **37 / 1,194 token (3.1%)** ở quyết định cuối `<tool_call>…</tool_call><|im_end|>` (bao gồm cả token dừng `<|im_end|>`), còn toàn bộ system prompt, 5 luật vận hành, câu hỏi người dùng, các lượt trước đó, khối `<tool_response>` và thẻ `<think>\n\n</think>` rỗng đều bị mask (`labels = -100`).
- `<tool_response>` (tool result) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ thế giới/database chứ không phải lời của model; tính loss lên phần này sẽ dạy model tự bịa (hallucinate) kết quả quan sát thay vì đọc dữ liệu thật trả về.
- Nếu dùng mode `everything` (1,194 / 1,194 token mang loss), gần 97% tín hiệu gradient sẽ bị lãng phí vào việc học thuộc prompt cố định và bịa nội dung `<tool_response>`, làm loãng quá trình học quyết định gọi tool.
- Kiểm tra `position_check` cho thấy nếu render cả trajectory 4 bước trong một dòng thì chỉ **1/4** lượt có prefix khớp lúc inference (do chat template của Qwen3 chỉ chèn khối `<think>\n\n</think>` rỗng ở lượt assistant cuối); tách mỗi quyết định thành một dòng giúp đạt `prompt_alignment_ok = True` cho mọi điểm quyết định.
