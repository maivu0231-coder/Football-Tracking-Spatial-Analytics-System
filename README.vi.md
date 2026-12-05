[English](README.md) | [Tiếng Việt](README.vn.md)

# Football Analyst Project

Hệ thống phân tích trận đấu bóng đá dựa trên thị giác máy tính (Computer Vision), có khả năng phát hiện và theo dõi cầu thủ, trọng tài và quả bóng; phân chia cầu thủ vào các đội dựa trên màu áo; chiếu vị trí của cầu thủ lên bản đồ sân bóng 2D; đồng thời tính toán tốc độ, quãng đường di chuyển của cầu thủ và thống kê thời lượng kiểm soát bóng của từng đội.

## Mục lục

- [Football Analyst Project](#football-analyst-project)
  - [Mục lục](#mục-lục)
  - [Tên dự án](#tên-dự-án)
  - [Demo](#demo)
  - [Giới thiệu](#giới-thiệu)
  - [Các tính năng](#các-tính-năng)
  - [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
    - [Pipeline hiện tại (`main.py`)](#pipeline-hiện-tại-mainpy)
    - [Các phương pháp thử nghiệm trong `experiment/`](#các-phương-pháp-thử-nghiệm-trong-experiment)
  - [Công nghệ sử dụng](#công-nghệ-sử-dụng)
  - [Mô hình và huấn luyện](#mô-hình-và-huấn-luyện)
  - [Cài đặt](#cài-đặt)
    - [Yêu cầu](#yêu-cầu)
    - [Thiết lập môi trường](#thiết-lập-môi-trường)
  - [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)
    - [1. Cấu hình đường dẫn file](#1-cấu-hình-đường-dẫn-file)
    - [2. Chạy dự án](#2-chạy-dự-án)
    - [3. Stub/Cache](#3-stubcache)
    - [4. Cấu hình bản đồ thu nhỏ](#4-cấu-hình-bản-đồ-thu-nhỏ)
  - [Kết quả và đánh giá](#kết-quả-và-đánh-giá)
    - [1. Phát hiện cầu thủ](#1-phát-hiện-cầu-thủ)
    - [2. Phát hiện bóng](#2-phát-hiện-bóng)
    - [3. Phát hiện keypoint sân bóng](#3-phát-hiện-keypoint-sân-bóng)
    - [4. Hạn chế](#4-hạn-chế)
  - [Cấu trúc dự án](#cấu-trúc-dự-án)
  - [Tài liệu tham khảo](#tài-liệu-tham-khảo)

## Tên dự án

**Football Analyst AI — Phân tích và trực quan hóa trận đấu bóng đá**

## Demo

Video kết quả mẫu được lưu tại `Outputs/Match_Video_R.mp4`.

Hình ảnh bên dưới minh họa một khung hình được trích xuất từ video đã xử lý:

![Demo Result](Images/image-1.png)

## Giới thiệu

Dự án này xử lý các video trận đấu bóng đá được ghi lại bằng camera truyền hình. Hệ thống kết hợp phát hiện đối tượng (Object Detection), theo dõi nhiều đối tượng qua các khung hình video (Multi-Object Tracking) và phát hiện các điểm mốc trên sân bóng (Football Pitch Landmark Detection).

Các điểm mốc sân bóng được phát hiện sẽ được ghép nối với tọa độ tương ứng trên một sân bóng tiêu chuẩn để ước tính ma trận Homography cho từng khung hình. Phép biến đổi này cho phép chiếu vị trí của cầu thủ, trọng tài và quả bóng lên bản đồ sân bóng thu nhỏ (Minimap).

Tọa độ trên mặt phẳng sân bóng, được đo bằng mét, cũng được sử dụng để tính toán tốc độ và tổng quãng đường di chuyển của cầu thủ.

Các yếu tố như chuyển động lia camera, phóng to/thu nhỏ, hiện tượng che khuất, biến dạng phối cảnh và chất lượng phát hiện keypoint đều có thể ảnh hưởng đến độ chính xác của kết quả. Vì vậy, các vị trí chiếu lên minimap và các phép đo vật lý nên được xem là giá trị ước lượng phụ thuộc vào chất lượng video và mô hình, thay vì các phép đo có độ chính xác tuyệt đối.

## Các tính năng

- Phát hiện và theo dõi cầu thủ, trọng tài và quả bóng. Việc phát hiện bóng được thực hiện bằng một mô hình chuyên biệt, kết hợp với bước nội suy để ước lượng các vị trí bóng bị bỏ sót.
- Phân chia cầu thủ thành hai đội dựa trên đặc trưng màu sắc áo đấu.
- Phát hiện các keypoint/điểm mốc trên sân bóng bằng mô hình phát hiện keypoint chuyên biệt.
- Ước tính ma trận Homography giữa các điểm mốc được phát hiện và tọa độ sân bóng mục tiêu bằng cách ghép nối ID landmark và sử dụng RANSAC để loại bỏ các điểm ngoại lai.
- Tạo bản đồ sân bóng 2D thu nhỏ (Minimap), chiếu vị trí các đối tượng lên bản đồ và chồng lớp minimap bán trong suốt lên video đầu ra.
- Tính toán tốc độ cầu thủ (km/h) và tổng quãng đường di chuyển (m) bằng `position_pitch`. Khi Homography không thể cung cấp tọa độ này, `position_transformed`, được suy ra từ `position_adjusted`, sẽ được sử dụng làm phương án thay thế với đơn vị mét.
- Ước lượng thời lượng kiểm soát bóng của từng đội.
- Lưu kết quả suy luận trung gian dưới dạng file pickle stub nhằm tăng tốc các lần chạy tiếp theo khi chỉ thay đổi thành phần trực quan hóa hoặc phân tích.

## Kiến trúc hệ thống

### Pipeline hiện tại (`main.py`)

```text
Video đầu vào
   │
   ├─ Detector/Tracker ───────────────► Theo dõi cầu thủ, trọng tài và bóng
   ├─ Keypoint Model ─────────────────► Các điểm mốc sân bóng trong từng khung hình
   ├─ TeamAssigner ───────────────────► Nhãn đội bóng / màu áo
   ├─ Ball Interpolation ─────────────► Quỹ đạo bóng liên tục hơn
   ├─ CameraMovement (optical flow) ──► Ước lượng độ dịch chuyển của camera
   ├─ MiniMap / Homography RANSAC ────► position_pitch và position_minimap
   ├─ ViewTransformer ────────────────► position_transformed dự phòng từ position_adjusted
   ├─ Measurement ────────────────────► Ưu tiên position_pitch; sử dụng position_transformed khi cần
   ├─ Ball Possession ────────────────► Thống kê thời lượng kiểm soát bóng
   └─ Annotation ─────────────────────► Video đầu ra
```

Pipeline được thực thi thông qua `main.py`, trong khi các phần triển khai chi tiết được tổ chức thành các package bên trong thư mục `src/`.

Khi không thể ước tính ma trận Homography đủ tin cậy cho một khung hình, pipeline sử dụng phép biến đổi phối cảnh cố định được triển khai trong `experiment/View_Transform` để chuyển đổi `position_adjusted` (tọa độ pixel đã được bù chuyển động camera) thành `position_transformed` (tọa độ tính bằng mét).

Module đo lường ưu tiên sử dụng `position_pitch` bất cứ khi nào có thể và chỉ sử dụng tọa độ dự phòng khi cần thiết.

Phương pháp dự phòng này giúp duy trì việc đo lường trong các khung hình mà quá trình ước tính Homography thất bại. Tuy nhiên, độ chính xác của nó phụ thuộc vào bốn điểm hiệu chuẩn cố định và có thể giảm khi góc camera thay đổi.

### Các phương pháp thử nghiệm trong `experiment/`

`experiment/View_Transform` và `experiment/Camera_movement` đại diện cho **các phương pháp thử nghiệm ban đầu**, tách biệt với phương pháp chiếu minimap dựa trên landmark hiện đang được triển khai trong `src/Minimap`.

1. Sử dụng Optical Flow Lucas–Kanade để theo dõi các đặc trưng giữa những khung hình liên tiếp.
2. Ước lượng độ dịch chuyển của camera từ Optical Flow, tích lũy chuyển động camera và trừ độ dịch chuyển này khỏi vị trí của các đối tượng để bù chuyển động camera.
3. Chọn thủ công **bốn điểm cố định trong video** (tọa độ pixel tương ứng với một góc nhìn camera cụ thể) và ghép nối chúng với bốn góc của vùng sân bóng mục tiêu.
4. Tính toán ma trận Homography bằng `cv2.getPerspectiveTransform` để biến đổi tọa độ pixel thành tọa độ trên mặt phẳng sân bóng.

Phương pháp thử nghiệm này phụ thuộc vào bốn điểm đã chọn và góc camera. Khi góc camera thay đổi đáng kể, các điểm cố định không còn đại diện chính xác cho khung hình mới. Vì vậy, không nên xem đây là một giải pháp Homography thích ứng cho tất cả các khung hình.

## Công nghệ sử dụng

- **Python**
- **OpenCV:** Đọc/ghi video, xử lý ảnh, Optical Flow và các phép biến đổi phối cảnh.
- **Ultralytics YOLO:** Suy luận bằng các mô hình phát hiện đối tượng và phát hiện keypoint.
- **PyTorch / Torchvision:** Môi trường thực thi mô hình.
- **NumPy, Pandas:** Xử lý tọa độ và thao tác dữ liệu theo dõi đối tượng.
- **scikit-learn:** Phân cụm màu áo đấu.
- **Supervision:** Hỗ trợ xử lý và theo dõi đối tượng (khi được bật trong cấu hình hiện tại).

Các thư viện cần thiết được liệt kê trong `requirements.txt`. Các phiên bản được chỉ định trong file đại diện cho phiên bản tối thiểu cần thiết. Môi trường PyTorch và CUDA cần được cấu hình phù hợp với khả năng tương thích của phần cứng.

## Mô hình và huấn luyện

Các trọng số mô hình được lưu trong `src/Models/`, bao gồm các file dành cho phát hiện bóng/cầu thủ và phát hiện keypoint sân bóng, chẳng hạn như `balltracker.pt` và `downloaded_pitch.pt`.

Module `Tracker` chịu trách nhiệm khởi tạo các mô hình phát hiện đối tượng và phát hiện bóng, trong khi mô hình keypoint cung cấp các điểm mốc trên sân bóng để phục vụ quá trình ước tính Homography.

## Cài đặt

### Yêu cầu

- Python 3.10–3.12 (ưu tiên phiên bản tương thích với bản PyTorch được cài đặt).
- Windows, Linux hoặc macOS.
- GPU NVIDIA/CUDA (không bắt buộc; chạy trên CPU có thể chậm hơn).
- Video đầu vào và các file trọng số mô hình được đặt trong `src/Models/`.

### Thiết lập môi trường

Từ thư mục gốc của dự án:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Cài đặt PyTorch/Torchvision tương thích với phiên bản CPU hoặc CUDA của bạn bằng cách làm theo hướng dẫn cài đặt chính thức của PyTorch. Sau đó, cài đặt các thư viện phụ thuộc còn lại:

```powershell
pip install -r requirements.txt
```

Trên Linux/macOS, kích hoạt môi trường ảo bằng lệnh:

```bash
source .venv/bin/activate
```

## Hướng dẫn sử dụng

### 1. Cấu hình đường dẫn file

Mở `main.py` và kiểm tra các biến sau:

- `input_video_path`
- `output_video_path`
- `stub_path`
- `camera_stub_path`

Các đường dẫn hiện tại trong file tuân theo cấu trúc thư mục cha `Personal_Project/Football_Analyst_Project/...`. Nếu bạn chạy dự án trực tiếp từ thư mục gốc hoặc đặt dự án ở một vị trí khác, hãy cập nhật các đường dẫn tương ứng. Ví dụ:

```python
input_video_path = "Inputs/videomy.mp4"
output_video_path = "Outputs/Match_Video_R.mp4"
stub_path = "Stubs/stub_minimap_ball_v3.pkl"
camera_stub_path = "Stubs/camera_movement_stub.pkl"
```

Đảm bảo các thư mục `Outputs/` và `Stubs/` đã tồn tại, video đầu vào có thể được mở và các đường dẫn đến trọng số mô hình trong `src/Tracker/Tracker.py` trỏ đến những file hợp lệ.

### 2. Chạy dự án

```powershell
python main.py
```

Video đã được chú thích sẽ được lưu tại vị trí được chỉ định bởi `output_video_path`.

### 3. Stub/Cache

Trong `main.py`, đặt `use_stub=True` cho phép pipeline tải các kết quả đã được lưu trong bộ nhớ đệm trước đó nếu file stub tồn tại.

Khi thay đổi video đầu vào, mô hình, tham số suy luận hoặc logic theo dõi, hãy sử dụng một đường dẫn stub mới hoặc đặt `use_stub=False` để tạo lại dữ liệu.

Các stub phát hiện đối tượng và stub chuyển động camera được lưu riêng biệt. Dữ liệu cache hiện có có thể không tương thích với những thay đổi mới hơn.

### 4. Cấu hình bản đồ thu nhỏ

Kiểm tra `keypoint_to_target` và `target_points` trong `src/Minimap/minimap.py` để đảm bảo các keypoint của mô hình được ánh xạ chính xác đến những điểm mốc sân bóng tương ứng.

Không thêm các ánh xạ chỉ dựa trên thứ tự ID của keypoint mà chưa kiểm tra chúng với các hình ảnh đã được gán nhãn.

Khi không có đủ các cặp điểm tương ứng hoặc điểm inlier đáng tin cậy, phép chiếu có thể giữ lại ma trận Homography gần nhất trong một số khung hình hoặc không thể tạo ra vị trí mới. Cần lưu ý hạn chế này khi đánh giá kết quả đầu ra.

## Kết quả và đánh giá

Video đầu ra trực quan hóa quá trình theo dõi đối tượng, màu sắc đội bóng, minimap, vị trí bóng và các phép đo tốc độ/quãng đường di chuyển của cầu thủ, cùng với thông tin kiểm soát bóng khi tính năng này được bật.

`Outputs/Match_Video_R.mp4` là video mẫu đã xử lý được cung cấp trong dự án.

### 1. Phát hiện cầu thủ

Đánh giá khả năng phát hiện cầu thủ của mô hình trên các hình ảnh thuộc tập dữ liệu kiểm thử.

**Các chỉ số đánh giá:**

| Chỉ số | Kết quả |
|---|---:|
| Precision | 0.9840 |
| Recall | 0.9730 |
| mAP@50 | 0.9730 |
| mAP@50-95 | 0.8207 |

**Kết quả trực quan hóa:**

![Confusion Matrix](Images/image-2.png)

![Evaluation Curves](Images/image-3.png)

### 2. Phát hiện bóng

Đánh giá khả năng phát hiện bóng của mô hình trong các điều kiện thi đấu khác nhau, đặc biệt khi quả bóng có kích thước nhỏ hoặc xuất hiện ở vị trí xa camera.

**Các chỉ số đánh giá:**

| Chỉ số | Kết quả |
|---|---:|
| Precision | 0.9771 |
| Recall | 0.5455 |
| mAP@50 | 0.7280 |
| mAP@50-95 | 0.3572 |

**Kết quả trực quan hóa:**

![Confusion Matrix](Images/image-4.png)

![Evaluation Curves](Images/image-5.png)

### 3. Phát hiện keypoint sân bóng

Đánh giá khả năng xác định chính xác các keypoint trên sân bóng của mô hình.

Các keypoint này được sử dụng để tính toán Homography, biến đổi tọa độ từ video gốc sang mặt phẳng sân bóng và xây dựng minimap.

**Các chỉ số đánh giá:**

| Chỉ số | Kết quả |
|---|---:|
| Pose Precision | 0.9894 |
| Pose Recall | 1.0000 |
| Pose mAP@50 | 0.9950 |
| Pose mAP@50-95 | 0.7205 |

**Kết quả trực quan hóa:**

![Confusion Matrix](Images/image-6.png)

![Evaluation Curves](Images/image-7.png)

### 4. Hạn chế

Các hạn chế sau đây được xác định thông qua quá trình đánh giá thực nghiệm:

- **Phát hiện cầu thủ:** Cầu thủ có thể khó được phát hiện khi bị che khuất hoặc xuất hiện ở vị trí quá xa camera.
- **Phát hiện bóng:** Bóng có thể bị bỏ sót khi di chuyển nhanh, có kích thước rất nhỏ hoặc bị che khuất.
- **Phát hiện keypoint sân bóng:** Độ chính xác của keypoint có thể bị ảnh hưởng bởi góc camera, hiện tượng che khuất đối tượng và chất lượng hình ảnh.

## Cấu trúc dự án

```text
Football_Analyst_Project/
├── experiment/
│   ├── Camera_movement/       # Optical Flow và ước lượng chuyển động camera (phương pháp thử nghiệm ban đầu)
│   └── View_Transform/        # Homography dựa trên 4 cặp điểm cố định (phương pháp thử nghiệm ban đầu)
├── Inputs/                    # Video đầu vào
├── Outputs/                   # Video và hình ảnh đã xử lý
├── Stubs/                     # Các file cache pickle cho theo dõi đối tượng và chuyển động camera
├── src/
│   ├── Color_Analyst/         # Notebook phân tích màu sắc
│   ├── Constant/              # Các hằng số của dự án
│   ├── Distance_And_Velocity/ # Tính toán và trực quan hóa quãng đường, tốc độ
│   ├── Minimap/               # Sân bóng mục tiêu, ánh xạ keypoint, Homography và minimap
│   ├── Models/                # Trọng số mô hình (.pt)
│   ├── Team_Assigner/         # Phân chia đội bóng dựa trên màu áo
│   ├── Tracker/               # Phát hiện, theo dõi và chú thích video
│   └── Utils/                 # Các hàm tiện ích xử lý tọa độ và video
├── main.py                    # Thực thi pipeline chính
├── requirements.txt           # Các thư viện Python cần thiết
└── README.md
```

## Tài liệu tham khảo

- [Ultralytics Documentation](https://docs.ultralytics.com/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [OpenCV: Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html)
- [PyTorch Installation Guide](https://pytorch.org/get-started/locally/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)