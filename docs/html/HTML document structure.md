🌐 **Basic HTML Document Structure Explained**
==============================================
Below is the minimal, standard structure for any modern HTML5 page:

```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>My Website</title>
    </head>
    <body>
    
    </body>
    </html>
```
    

* * *

✅ **1\. `<!DOCTYPE html>`**
===========================

### ✔ What it is:

A declaration that tells the browser **“this is an HTML5 document.”**

### ✔ Why it matters:

*   Enables modern browser features
    
*   Ensures consistent rendering
    

* * *

✅ **2\. `<html>` … `</html>`**
==============================

### ✔ What it is:

The **root element** of the entire webpage.  
Everything you write must stay **inside** `<html>...</html>`.

### ✔ Common attribute:

    <html lang="en">
    

`lang="en"` helps search engines and screen readers.

* * *

✅ **3\. `<head>` … `</head>`**
==============================

### ✔ What it contains:

Information _about_ the page — not visible on the screen.

Common items inside `<head>`:

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <link rel="stylesheet" href="style.css">
    

### ✔ Purpose:

*   Character encoding
    
*   SEO meta tags
    
*   Page title
    
*   CSS files
    
*   Fonts and scripts
    

* * *

✅ **4\. `<body>` … `</body>`**
==============================

### ✔ What it contains:

Everything visible on the webpage:

    text  
    images  
    buttons  
    forms  
    navigation  
    sections  
    footers  
    

Example:

    <body>
        <h1>Hello World!</h1>
        <p>Welcome to my website.</p>
    </body>
    

* * *

🎯 **Final Summary**
====================

| Part | Purpose |
| --- | --- |
| `<!DOCTYPE html>` | Tells browser to use HTML5 |
| `<html>` | The entire document |
| `<head>` | Hidden metadata, CSS, title |
| `<body>` | All visible content |

* * *

