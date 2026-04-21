# 🚒 Lab AI: Robot Tìm đường trong mê cung

## 📌 Giới thiệu

Bài lab mô phỏng robot cứu hộ tìm đường trong tòa nhà. Nhiệm vụ là đi từ điểm bắt đầu (**S**) đến đích (**G**) trong mê cung có vật cản.

Sử dụng 2 thuật toán:

- BFS (tìm kiếm theo chiều rộng)
- DFS (tìm kiếm theo chiều sâu)

---

## 🎯 Mục tiêu

- Hiểu nguyên lý BFS và DFS
- Cài đặt bằng Python
- So sánh hiệu quả giữa hai thuật toán

---

## 📁 Cấu trúc

maps/
├── maze_basic.py
└── maze_hard.py

src/
├── bfs_solver.py
├── dfs_solver.py
├── core_logic.py
└── main.py

---

## ⚙️ Mô tả

- Mê cung dạng ma trận 2D
- Ký hiệu:
  - `S`: bắt đầu
  - `G`: đích
  - `0`: đường đi
  - `1`: vật cản

Robot di chuyển theo 4 hướng: lên, xuống, trái, phải.

---

## 🚀 Chạy chương trình

```bash
python -m src.main

 🔍 So sánh nhanh

Tiêu chí	BFS	DFS
Đường đi	Tối ưu	Không chắc
Bộ nhớ	Cao	Thấp
Cách duyệt	Theo tầng	Đi sâu
```
