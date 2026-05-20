1. REST yeu cau dung danh tu so nhieu cho duong dan URL, khong dung dong tu. Dung hay sai?

Dung ve mat quy uoc thiet ke RESTful API.

Trong REST, URL nen dai dien cho tai nguyen, vi vay thuong dung danh tu so nhieu nhu /students, /products, /orders.
Hanh dong nen duoc the hien bang HTTP method nhu GET, POST, PUT, PATCH, DELETE, khong nen dua dong tu vao URL.

Vi du dung:
- GET /students
  -> Lay danh sach sinh vien.
- POST /students
  -> Tao moi mot sinh vien.

Vi du sai:
- GET /getStudents
  -> Sai vi URL dung dong tu "get".
- POST /createStudent
  -> Sai vi URL dung dong tu "create".


2. Tu cho 2 vi du dung va 2 vi du sai cho API quan ly sinh vien

2 vi du dung:
- GET /students
  -> Lay danh sach sinh vien.
- DELETE /students/10
  -> Xoa sinh vien co id la 10.

2 vi du sai:
- GET /getAllStudents
  -> Sai vi dung dong tu "get".
- POST /addStudent
  -> Sai vi dung dong tu "add".


3. Cac phuong thuc HTTP dung de lam gi?

| Method | Muc dich chinh | Co body khong? (thuong) |
|---|---|---|
| GET | Lay du lieu tu server | Khong |
| POST | Tao moi du lieu | Co |
| PUT | Cap nhat/thay the toan bo tai nguyen | Co |
| PATCH | Cap nhat mot phan tai nguyen | Co |
| DELETE | Xoa tai nguyen | Thuong khong |


4. Phan biet PUT va PATCH qua vi du nho

Gia su co san pham ban dau:

{
  "id": 1,
  "name": "But bi",
  "price": 5000
}

Neu dung:

PUT /products/1

Body:

{
  "name": "But muc"
}

Thi san pham sau khi cap nhat co the thanh:

{
  "name": "But muc"
}

Giai thich:
PUT thuong duoc hieu la thay the toan bo tai nguyen bang du lieu gui len. Vi body chi co truong name, cac truong khac nhu id va price co the bi mat neu server xu ly dung theo y nghia thay the toan bo.

Neu dung:

PATCH /products/1

Body:

{
  "name": "But muc"
}

Thi san pham sau khi cap nhat se la:

{
  "id": 1,
  "name": "But muc",
  "price": 5000
}

Giai thich:
PATCH chi cap nhat mot phan tai nguyen. Body co truong name nen chi truong name thay doi, cac truong khac van giu nguyen.

Su khac biet:
- PUT: cap nhat/thay the toan bo tai nguyen.
- PATCH: cap nhat mot phan tai nguyen.


5. Ma trang thai HTTP (status codes)

| Ma | Y nghia | Tinh huong vi du |
|---|---|---|
| 200 | OK - Yeu cau thanh cong | GET /students tra ve danh sach sinh vien thanh cong |
| 201 | Created - Tao moi thanh cong | POST /students tao moi sinh vien thanh cong |
| 204 | No Content - Thanh cong nhung khong tra ve noi dung | DELETE /students/10 xoa sinh vien thanh cong va khong tra ve body |
| 400 | Bad Request - Yeu cau sai cu phap hoac du lieu khong hop le | POST /students nhung thieu ten sinh vien |
| 404 | Not Found - Khong tim thay tai nguyen | GET /students/999 nhung khong co sinh vien id 999 |
| 500 | Internal Server Error - Loi phia server | Server bi loi khi truy van database |

