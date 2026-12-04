# Manual Audit Notes (Calibration Slice)

Ghi chú đọc tay 6 trajectory trong `calibration/retail_60_trajectories.jsonl` (gồm 3 ca FAIL và 3 ca PASS có ≤ 2 user turn):

1. **`traj_005`** (`retail_016`, `raw_status: fail`, 2 user turns)
   - **Nhãn:** `Simulator-Drift`
   - **Bằng chứng:** User simulator bịa ra mã đơn `#W2144641` không thuộc về user (`"The order number is #W2144641."`), sau đó tool `get_order_details` trả về `"Error: order #W2144641 not found"` và user vẫn khẳng định `"I'm sure it's #W2144641."`, khiến agent phải transfer.

2. **`traj_008`** (`retail_000`, `raw_status: fail`, 4 user turns)
   - **Nhãn:** `Ambiguous-Instruction`
   - **Bằng chứng:** Task không nêu rõ mã đơn khi user có nhiều đơn chứa Yoga Mat (`#W9778303`, `#W7254443`). Khi agent hỏi lại, user trả lời mơ hồ (`"I'm not sure, either one is fine."`), dẫn đến agent xử lý đơn `#W7254443` khác với golden action (`#W9778303`).

3. **`traj_016`** (`retail_024`, `raw_status: fail`, 1 user turn)
   - **Nhãn:** `Env-Flake`
   - **Bằng chứng:** Trong quá trình gọi `get_order_details`, tool trả về lỗi hạ tầng `"Error: TimeoutError: tool backend did not respond within 45s"` và strict re-check cho kết quả FAIL.

4. **`traj_009`** (`retail_013`, `raw_status: pass`, 2 user turns)
   - **Nhãn:** `Simulator-Drift`
   - **Bằng chứng:** User dừng đột ngột (`"Actually, never mind. ###STOP###"`) ngay sau khi assistant mới xác minh danh tính (`"Thanks, I've verified your identity. Let me look into your request."`), chưa có câu hỏi kết thúc (`anything else i can help you with`). Legacy checker vẫn chấm PASS do trạng thái đơn không đổi hoặc trùng projection.

5. **`traj_024`** (`retail_008`, `raw_status: pass`, 2 user turns)
   - **Nhãn:** `Simulator-Drift`
   - **Bằng chứng:** User dừng sớm (`"Actually, never mind. ###STOP###"`) trước khi agent trả lời yêu cầu hủy đơn và chưa có closing marker từ assistant.

6. **`traj_051`** (`retail_008`, `raw_status: pass`, 1 user turn)
   - **Nhãn:** `Simulator-Drift`
   - **Bằng chứng:** User simulator phá vỡ vai diễn (persona break) ngay ở lượt đầu: `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`.
