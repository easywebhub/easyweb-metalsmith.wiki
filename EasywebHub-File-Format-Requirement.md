### EasyWebHub có hai phần chính 
  - Content files: chứa thông tin, dữ liệu của website
  - Layout files: chứa giao diện của web site
  

### Content files có các loại chính

#### Dữ liệu dùng chung cho website:
Là các metadata định dạng json nằm trong thư mục ```/content/metadata/*.json```

  - ```global.json``` chứa thông tin chung về website, truy cập {{global.xxx}}
  - ```menu.json``` chứa thông tin về menu của website, truy cập {{menu.xxx}}
  - ```footer.json``` chứa thông tin về footer của website, truy cập {{footer.xxx}}


#### Markdown file (.md) chứa dữ liệu cho từng trang
```
---json
{
  "layout" : "index.html"         
  "url" : "url-of-that-page"
}
```