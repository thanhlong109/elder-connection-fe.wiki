NOTE
#CMD: 
- run project: npm run dev
- tải dependence: npm i + tên thư viện, lúc mới clone về thì npm i cho nó tải mấy thư viện trong file package
- tắt web: ctrl + C 

#Phím tắt:
-mutiple select: ctrl + D
-kéo xuống phần React Components: https://github.com/r5n-dev/vscode-react-javascript-snippets/blob/HEAD/docs/Snippets.md
-thường xuyên dùng: rafce 

#extention giúp code nhanh: -> lên youtube 

#Cấu trúc: 
- src:
1. assets:
Chứa các tài nguyên tĩnh bao gồm hình ảnh, phông chữ, biểu tượng ,video...
Ví dụ: assets/images/logo.png

2. components:
Chứa các khối xây dựng UI có thể tái sử dụng. Mỗi component đại diện cho một phần giao diện cụ thể.
Ví dụ: components/Button.tsx, components/Card.tsx

3. context:
Cung cấp cách chia sẻ dữ liệu giữa các component trong cây React mà không cần truyền props rõ ràng qua từng cấp.
Ví dụ: context/AuthContext.ts

4. hooks:
Là các hàm React tùy chỉnh cho phép "hook" vào các tính năng React như state và lifecycle methods. Chúng không phụ thuộc vào một component class cụ thể.
Ví dụ: hooks/useForm.ts, hooks/useFetchData.ts

5. layouts:
Xác định cấu trúc tổng thể cho các trang của ứng dụng. Chúng thường chứa các phần tử chung như header, footer và sidebar.
Ví dụ: layouts/MainLayout.tsx, layouts/AdminLayout.tsx

6. pages:
Chứa các trang riêng lẻ tạo nên UI của ứng dụng.
Ví dụ: pages/Home.tsx, pages/About.tsx

7. routes:
Ánh xạ URL đến các component hoặc layout cụ thể trong ứng dụng, xác định cách cấu trúc URL tương ứng với nội dung hiển thị.
Ví dụ: routes/index.ts

8. services:
Xử lý tương tác với API bên ngoài, cơ sở dữ liệu hoặc các dịch vụ khác.đóng gói logic để truy xuất và thao tác dữ liệu.
Ví dụ: services/ApiService.ts

9. slices (Redux):
sử dụng Redux để quản lý state, slices đại diện cho cách thức modular để quản lý state ứng dụng. kết hợp reducers, actions và selectors liên quan đến một domain cụ thể trong ứng dụng
Ví dụ: slices/userSlice.ts

10. types (TypeScript):
chứa các kiểu và interface tùy chỉnh định nghĩa cấu trúc dữ liệu.
Ví dụ: types/user.ts

11. utils:
Chứa các hàm tiện ích được sử dụng trong suốt ứng dụng nhưng không thuộc về một component hoặc service cụ thể.
Ví dụ: utils/formatDate.ts, utils/validateEmail.ts

--> còn mấy khác nữa mà mấy này là form chung cơ bản rùi

