

🚦 Smart Route Traffic Analyzer
1️⃣ Tổng quan dự án

Smart Route Traffic Analyzer là hệ thống mô phỏng và phân tích dữ liệu GPS của xe chạy trên bản đồ thật.

Dự án gồm:

80%: GPS Simulator (giả lập xe chạy)

20%: Bản đồ thật lấy từ OpenStreetMap

Lưu dữ liệu vào PostgreSQL

Phân tích mật độ giao thông

Hiển thị dashboard

2️⃣ Bài toán nghiệp vụ
🎯 Mục tiêu

Giả lập nhiều xe chạy trên bản đồ TP.HCM

Gửi dữ liệu GPS mỗi 2–5 giây

Lưu lại lịch sử di chuyển

Phân tích:

Xe nào đang ở đâu

Đoạn đường nào đông

Tính quãng đường đã đi

🧠 Use Case
Actor:

Hệ thống

Admin (xem dashboard)

Flow:

Hệ thống tải bản đồ từ OpenStreetMap

Sinh route ngẫu nhiên

Xe chạy theo route

GPS được gửi về backend

Lưu vào database

Dashboard đọc DB và hiển thị

3️⃣ Kiến trúc hệ thống
GPS Simulator
        ↓
FastAPI Backend
        ↓
PostgreSQL
        ↓
Streamlit Dashboard
🔹 Giải thích từng thành phần
1️⃣ Simulator

Tạo route bằng thuật toán shortest path

Sinh GPS mỗi vài giây

2️⃣ Backend (FastAPI)

Nhận GPS data

Lưu database

Cung cấp API cho dashboard

3️⃣ Database (PostgreSQL)

Lưu vehicle

Lưu gps log

Lưu road segment

4️⃣ Dashboard (Streamlit)

Hiển thị bản đồ

Thống kê mật độ

4️⃣ Phân tích thiết kế hệ thống
📌 Thành phần chính
Vehicle

id

biển số

trạng thái

GPS Log

vehicle_id

latitude

longitude

timestamp

speed

Road Segment

id

start_node

end_node

length

📌 Luồng dữ liệu
Simulator → POST /gps → DB → Dashboard query
5️⃣ Database Schema (SQL)
CREATE TABLE vehicles (
    id SERIAL PRIMARY KEY,
    plate_number VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE gps_logs (
    id SERIAL PRIMARY KEY,
    vehicle_id INT REFERENCES vehicles(id),
    latitude FLOAT,
    longitude FLOAT,
    speed FLOAT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
6️⃣ Structure thư mục chuẩn
smart-route-traffic-analyzer/
│
├── app/
│   ├── main.py
│   ├── api/
│   │   └── gps.py
│   ├── services/
│   │   ├── map_service.py
│   │   └── traffic_service.py
│   ├── models/
│   │   └── models.py
│   └── database/
│       └── connection.py
│
├── simulator/
│   └── gps_simulator.py
│
├── dashboard/
│   └── dashboard.py
│
├── requirements.txt
├── README.md
└── .env
7️⃣ Setup môi trường từ đầu
Bước 1: Tạo project
mkdir smart-route-traffic-analyzer
cd smart-route-traffic-analyzer
Bước 2: Tạo virtual environment
python -m venv venv

Activate:

Mac/Linux:

source venv/bin/activate

Windows:

venv\Scripts\activate
Bước 3: Cài thư viện
pip install fastapi uvicorn sqlalchemy psycopg2-binary osmnx networkx streamlit python-dotenv
Bước 4: Tạo file requirements.txt
pip freeze > requirements.txt
8️⃣ Tải bản đồ thật từ OpenStreetMap

Dùng thư viện osmnx:

import osmnx as ox

place_name = "Ho Chi Minh City, Vietnam"
G = ox.graph_from_place(place_name, network_type="drive")

Bạn đã có:

Node (giao điểm)

Edge (đoạn đường)

Length (độ dài thật)

Đây chính là phần dữ liệu thật 20%.

9️⃣ Backend FastAPI cơ bản
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Smart Route Traffic Analyzer Running"}

Chạy:

uvicorn app.main:app --reload
🔟 Simulator cơ bản
import random
import networkx as nx

route = nx.shortest_path(G, start, end, weight="length")

for node in route:
    lat = G.nodes[node]['y']
    lon = G.nodes[node]['x']
    send_to_api(lat, lon)
1️⃣1️⃣ Dashboard cơ bản (Streamlit)
import streamlit as st
import pandas as pd

st.title("Traffic Dashboard")

data = load_gps_data()
st.map(data)

Chạy:

streamlit run dashboard/dashboard.py
1️⃣2️⃣ Roadmap làm dự án
Tuần 1

Setup môi trường

Tải bản đồ OSM

Viết simulator

Tuần 2

Xây backend

Lưu DB

Tuần 3

Làm dashboard

Thống kê mật độ

Tuần 4

Refactor

Viết README

Deploy (optional)

1️⃣3️⃣ Khi hoàn thành bạn đạt được gì?

Bạn sẽ hiểu:

Graph algorithm

GPS data flow

REST API

Database design

Data streaming simulation

System design cơ bản

Đây là mức rất tốt cho Fresher Python Backend.