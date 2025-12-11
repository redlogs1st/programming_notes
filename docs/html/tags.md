## Tìm hiểu về HTML Tag ?
 Tag là một từ khoá được bao quanh bởi cặp dấu ngoặc nhọn <>
 Ví dụ: 
    ```html
    <p>
    <h1>
    <img>
    ```
 Có 3 kiểu Tag:  
 Tag mở : ```<p>```  
 Tag đóng : ```</p>```  
 Tag tự đóng : ```<img/>, <br/>, <hr/>```  
 Tag nói cho trình duyệt biết rằng loại nội dung mà nó sẽ chứa

## HTML Element là gì ?

 ```Element  = Tag mở + nội dung + Tag đóng```  
 Ví dụ : ```<p>Hello World</p>```
 => đây là một Element  
 Thậm chí một element rỗng : ```<br>```  
 Tóm lại : HTML Element là cấu trúc đầy đủ của một đối tượng HTML  

## HTML Attribute là gì ? 

 Attribute sẽ cung cấp thông tin thêm cho một element  
 Ví dụ:  
 ```<img src="cat.jpg" width="300" alt="Cute cat">```

| Attribute | Value    |
| --------- | -------- |
| `src`     | cat.jpg  |
| `width`   | 300      |
| `alt`     | Cute cat |

Một số ví dụ khác:  
```html
<a href ="https://google.com" target="_blank">Google</a> 
<input type="email" placeholder="Enter email" required>
<div class ="card" id="header"> </div>
```
Attribute sẽ làm thay đổi cách hoạt động của một phần tử  
## Tổng quan 
```html
<a href="https://youtube.com" target="_blank" >Visit Youtube</a>
```
Trong đó  
✔ ```<a>``` → Tag  
✔ ```href="", target=""``` → Attributes  
✔ Visit YouTube → Nội dung
✔ ```</a>``` → Thẻ đóng  
✔ Mọi thứ kết kết hợp nhau → HTML Element  

Một số Tag phổ biến và Attribute của nó  

## 📌 Text Tags
| Tag        | ý nghĩa     |
| ---------- | ----------- |
| `<h1>`     | Heading     |
| `<p>`      | Paragraph   |
| `<span>`   | Inline text |
| `<strong>` | Bold        |
| `<em>`     | Italic      |

## 📌 Media Tags
| Tag       | Common Attributes       |
| --------- | ----------------------- |
| `<img>`   | src, alt, width, height |
| `<video>` | src, autoplay, controls |
| `<audio>` | src, controls           |

## 📌 Link & Navigation
| Tag     | Attributes   |
| ------- | ------------ |
| `<a>`   | href, target |
| `<nav>` | —            |

## 📌 Form Tags

| Tag        | Attributes                         |
| ---------- | ---------------------------------- |
| `<input>`  | type, value, placeholder, required |
| `<button>` | type, disabled                     |
| `<form>`   | action, method                     |

## Bài tập :  
Tạo một Profile Card:
```html
<div class ="card">
    <img src="images/avatar.png" width="120" alt="User Avatar">
    <h2>John Doe</h2>
    <p>Web Developer</p>
    <a href="https://github.com" target="_blank">My GitHub</a>
</div>
```
Tạo form Login:
```html
<form action="/login" method="POST">
    <input type="email" placeholder="Email" required>
    <input type="password" placeholder="Password" required>
    <button type="submit"> Login</button>
</form>
```
