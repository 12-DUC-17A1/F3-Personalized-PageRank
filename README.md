# F3 — Ứng dụng Personalized PageRank trong khuyến nghị kết nối trên mạng xã hội

Đồ án học phần **Hệ khuyến nghị** — Trường Đại học Kinh tế - Kỹ thuật Công nghiệp (UNETI).
Sinh viên: Đặng Minh Đức — 23174600031 — DHKL17A1HN. Giảng viên hướng dẫn: Trần Bảo Trung.

## Bài toán
Gợi ý cho mỗi người dùng 10 người nên kết bạn, chỉ dựa trên cấu trúc mạng quan hệ bạn bè (bài toán dự đoán liên kết).

## Dữ liệu
SNAP Social Circles: Facebook (`data/facebook_combined.txt`) — 4.039 người dùng, 88.234 quan hệ bạn bè.
Nguồn: https://snap.stanford.edu/data/ego-Facebook.html

## Phương pháp
- **Mô hình:** Personalized PageRank, π = α·e_q + (1 − α)·Pᵀπ, với α là xác suất quay về (Chương 11 tài liệu học tập).
- **Baseline:** Common Neighbors, Jaccard Coefficient, Adamic-Adar; thêm PageRank toàn cục để kiểm tra vai trò cá nhân hoá.
- **Đánh giá:** ẩn 20% số cạnh làm tập test, giữ một cây khung ngẫu nhiên trong train; Precision@10, Recall@10, NDCG@10 (Chương 8); α chọn bằng tập validation tách từ train; lặp lại trên 5 lần chia dữ liệu (seed 42–46).
- **Kiểm định thống kê:** paired t-test, Wilcoxon và bootstrap theo người dùng (10.000 lần) cho chênh lệch NDCG@10 giữa PPR và Adamic-Adar.

## Kết quả chính (trung bình ± độ lệch chuẩn qua 5 lần chia)

| Phương pháp | Precision@10 (%) | Recall@10 (%) | NDCG@10 |
|---|---|---|---|
| Common Neighbors | 36,97 ± 0,09 | 48,96 ± 0,25 | 0,5973 ± 0,0012 |
| Jaccard | 34,96 ± 0,23 | 43,53 ± 0,65 | 0,5527 ± 0,0021 |
| Adamic-Adar | 37,92 ± 0,11 | 50,82 ± 0,25 | 0,6145 ± 0,0018 |
| PPR, α = 0,1 | 31,39 ± 0,20 | 41,63 ± 0,15 | 0,5133 ± 0,0019 |
| **PPR, α chọn bằng validation (0,6–0,7)** | **38,54 ± 0,09** | **51,92 ± 0,30** | **0,6259 ± 0,0013** |

PPR hơn Adamic-Adar ở cả 5/5 lần chia; chênh lệch NDCG@10 có ý nghĩa thống kê (paired t-test p < 10⁻¹¹ ở mỗi lần chia, khoảng tin cậy 95% bootstrap đều nằm trên 0; gộp 5 lần chia: t = 14,80, p = 1,2 × 10⁻⁴).

## Cách chạy
```
pip install numpy scipy pandas matplotlib networkx
```
Mở `f3_ppr.ipynb` và chọn **Run All** (khoảng 10–15 phút, tuỳ cấu hình máy). Mọi kết quả dùng random seed cố định nên chạy lại cho cùng số liệu (trừ thời gian chạy).

## Nội dung notebook
1. Thống kê dữ liệu
2. Chia train/test (giữ cây khung ngẫu nhiên)
3. Cài đặt và kiểm chứng công thức (1)–(6): ma trận chuyển, PPR, PageRank toàn cục, PageRank theo tập mẫu
4. Ba baseline (7)–(9)
5. Đánh giá theo (10)–(13) với seed 42, khảo sát α, PageRank toàn cục
6. Thực nghiệm mở rộng: 5 lần chia, theo K, theo nhóm người dùng, người dùng 1–4 bạn, so sánh từng người dùng, ví dụ khuyến nghị, thời gian chạy
7. Tính lại các ví dụ tính tay 1–6 và vẽ Hình 1
8. Kiểm định thống kê cặp giữa PPR và Adamic-Adar

## Cấu trúc thư mục
```
f3_ppr.ipynb                      notebook chính
data/facebook_combined.txt        dữ liệu
hinh_phan_phoi_bac.png            phân phối số bạn bè (Hình 2)
hinh_khao_sat_alpha.png           ảnh hưởng của α (Hình 3)
hinh_theo_nhom_bac.png            NDCG@10 theo nhóm người dùng (Hình 4)
hinh_do_thi_vi_du.png             đồ thị ví dụ 5 người dùng (Hình 1)
ket_qua_so_bo.csv                 so sánh các phương pháp, seed 42
ket_qua_khao_sat_alpha.csv        khảo sát α (validation và test)
ket_qua_nhieu_seed.csv            trung bình ± độ lệch chuẩn qua 5 lần chia
ket_qua_nhieu_seed_chi_tiet.csv   kết quả từng lần chia
ket_qua_theo_K.csv                kết quả theo K = 5, 10, 20
ket_qua_theo_nhom_bac.csv         NDCG@10 theo nhóm số bạn
ket_qua_nguoi_it_ban.csv          người dùng có 1–4 bạn
vi_du_khuyen_nghi.csv             Top-10 khuyến nghị cho người dùng 2371
thoi_gian_chay.csv                thời gian chạy
kiem_dinh_thong_ke.csv            kiểm định thống kê cặp PPR so với Adamic-Adar
```
