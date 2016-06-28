### Website EasyWebHub có hai phần chính 
  
  1. **Content** files: chứa thông tin, dữ liệu của website
    - Cho phép thêm mới, sửa đổi dữ liệu đang có, ưu tiên cho Content Admin sử dụng
  - **Layout** files: chứa giao diện của web site
    - Cho phép điều chỉnh, thay đổi giao diện bất kỳ trong website.
    - Phân quyền cho front-end Developer, và giới hạn với Content Admin.

#### Content files gồm

**Dữ liệu dùng chung (```/content/metadata/*.json```)**: Là các metadata định dạng json

  - ```global.json``` chứa thông tin chung về website, truy cập {{global.xxx}}
  - ```menu.json``` chứa thông tin về menu của website, truy cập {{menu.xxx}}
  - ```footer.json``` chứa thông tin về footer của website, truy cập {{footer.xxx}}
  - Các tùy chọn bổ sung
    - ```category.json``` chứa thông tin dùng chung cho trang danh mục của website

**Dữ liệu cho từng trang (```/content/*.md```)**: là 1 file gồm 2 phần front-matter và markdown format

  - **front-matter** nằm phần đầu trong của file bắt đầu bằng ```---json``` và kết thúc ```---```
    - bên trong là json format có 2 giá trị mặc định
      ```
      {
        "layout" : "index.html",    "url" : "url-of-page"
      }
     ```    
    - **layout** là thiết lập chỉ định giao diện sẽ sử dụng để hiển thị dữ liệu
    - **url** là thuộc tính yêu cầu của EasyWebHub và sẽ chính là url thực tế của trang
  - **markdown (tùy chọn)**  là phần còn lại của file và thường chứa bài viết chi tiết cho trang 

  - Tùy ý bổ sung dữ liệu cho phù hợp với nội dung từng trang
    - Thêm biến mới tùy ý trong **front-matter**, tránh trùng với biến có sẵn
    - Cho phép thêm **html code** vào trong phần **markdown**

#### Layout files gồm

  - **Giao diện hoàn chỉnh của một trang** là các file .html nằm trong thư mục ```/layout/*.html```

     - chứa ```html, css, js``` code tương tự
     - chứa ```{{ }}``` và các cú pháp khác của [HandlebarJS](http://handlebarsjs.com/)

  - **Block dùng chung giữa nhiều trang** nằm trong ```/layout/partial/*.html``` gồm các block cơ bản

    - ```header.html``` sử dụng dữ liệu trong ```global.json``` hoặc các metadata khác
    - ```menu.html``` sử dụng dữ liệu trong ```menu.json```
    - ```footer.html``` sử dụng dữ liệu trong ```footer.json```
 
  - **extend block** là cách mở rộng các partial có sẵn
    ```
    {{#extend "partial-name"}}
      {{#content "block-code-be-extend"}}
     ...
      {{/content}}
    {{/extend}}
    ```
  - **use block** sử dụng lại partial có sẵn
    ```
    {{#block "header"}} 
         {{> header}}
    {{/block}}
    ``` 