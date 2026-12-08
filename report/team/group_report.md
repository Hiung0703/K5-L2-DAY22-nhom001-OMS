# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Ca sáng class-a: 20 ảnh RGB tổng hợp SVIRO Renault Zoe, 960 × 640, CC BY-NC-SA 4.0. Seat map zoe_rear_v1: S3 trái ảnh, S4 giữa, S5 phải ảnh theo vị trí hông; S1/S2 không quan sát được.

## Before/after và ca khó

Hùng kiểm trực tiếp ba ca dưới đây và không thay đổi nhãn:

- **w05, S3:** Chủ thể quay ngược camera; thấy phần thân nhưng không nhận diện được mốc đầu. Không gán skeleton, giữ box OMS.
- **w09, S5:** Đầu nằm ngoài khung; không xác định được mốc đầu. Không gán skeleton, giữ box OMS.
- **w16, S3:** Sau khi phóng to, vùng đáy của vật vẫn quá tối để xác minh cạnh dưới của box. Giữ nguyên box và để vấn đề mở trong [nhật ký review](../../qc/review_log.csv).

## QC và quyết định bàn giao

**Đề xuất Hold.** [Phiếu QC](../../qc/qc_form.csv) và [nhật ký review](../../qc/review_log.csv) ghi bất đồng belt ở w11/w13 và seat ở w20. Hai lần check đều có 20 ảnh, 41 box, 8 skeleton, 0 ERROR và 9 REVIEW: 8 cờ can_review và 1 R_SCOPE ở w03. Chưa chốt scope của skeleton thứ hai tại w03 và chưa xác minh cạnh đáy box w16. Không có gold để kết luận tỷ lệ lỗi. Bản before là XML đầu vào đã lưu trước review; after là XML xuất từ CVAT sau review.

## Phân công và lệnh chạy lại

Phân công ban đầu: [TEAM.md](../../TEAM.md). Hùng tiếp nhận phần bản chính được giao cho Thư và Xuân Anh; Huy cung cấp hai bản độc lập. Hùng trực tiếp kiểm w05, w09 và w16.

**Minh bạch công cụ và đóng góp:** Các nhãn trong task OMS #53 và Pose #54 là bài làm thực tế của nhóm trên CVAT; không phải dữ liệu demo. Hùng trực tiếp kiểm w05, w09, w16; các kết luận QC/review khác được ghi theo xác nhận của người phụ trách trong bảng. Chưa có bằng chứng nhóm đã kiểm thủ công toàn bộ tọa độ box và keypoint. Các báo cáo cá nhân trong repo là bản nháp tổng hợp từ trao đổi của nhóm, không phải văn bản do từng thành viên tự viết; mỗi người cần rà soát, sửa và xác nhận báo cáo của mình trước khi nộp. [RULES.md](../../RULES.md) mô tả AI dùng để giải thích lệnh, hỗ trợ đọc lỗi hoặc làm công cụ bonus; việc dùng AI tạo nhãn chưa được nêu trong phạm vi đó, nên nhóm cần xác minh với Coach hoặc hoàn tất quy trình kiểm nhãn trước khi coi hồ sơ đã sẵn sàng nộp.

Từ gốc repo, với môi trường Python của lab đã kích hoạt (PowerShell):

```powershell
foreach ($side in 'before','after') {
    python -m oms_lab normalize --input exports/$side --manifest work/images.jsonl --out work/$side
    python -m oms_lab check --input work/$side --out reports/$side --config config/lab.yaml
}
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
