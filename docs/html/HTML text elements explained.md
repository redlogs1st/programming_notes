* * *

🔤 **HTML Text Elements Explained**
===================================

![](images/element.png)

![](images/_p_class_text_hello_world_p_.webp)

* * *

1️⃣ `<p>` — Paragraph
---------------------

**Purpose:** Holds blocks of text (normal sentences or paragraphs).

**Usage:**
```html
<p>This is a paragraph of text on a webpage.</p>
``` 

**When to use:**

*   For any regular text content
    
*   For grouped sentences
    

* * *

2️⃣ `<h1>–<h6>` — Headings
--------------------------

**Purpose:** Title & section headings.  
**`<h1>` is biggest, `<h6>` is smallest.**

**Usage:**
```html
<h1>Main Title</h1>
<h2>Section Title</h2>
<h3>Subsection Title</h3>
```

**SEO tip:**

*   Only **one `<h1>`** per page
    
*   Use headings to structure content logically
    

* * *

3️⃣ `<span>` — Inline Container
-------------------------------

**Purpose:** Wraps text **inside a sentence** to style or target with CSS/JS.

**Usage:**
```html
<p>This is a <span class="highlight">highlighted</span> word.</p>
```  

**When to use:**

*   To apply color, size, or style to part of a sentence
    
*   To attach JS events to part of text
    

**Inline element → does NOT break line**

* * *

4️⃣ `<strong>` — Important Text (Bold + Semantic Meaning)
---------------------------------------------------------

**Purpose:** Indicates importance. Browsers display it bold by default.

**Usage:**

```html 
<p>Please pay <strong>attention</strong> to this message.</p>
```
    

**Semantic meaning:**  
Screen readers emphasize it — good for accessibility.

* * *

5️⃣ `<em>` — Emphasized Text (Italic + Semantic Meaning)
--------------------------------------------------------

**Purpose:** Stresses a word or phrase (meaningful emphasis).

**Usage:**
```html
<p>This is <em>very</em> important!</p>
```

**Semantic meaning:**  
Screen readers change tone for emphasis.

* * *

🧩 Comparison Table
===================

| Element | Display | Semantic Meaning | Typical Use |
| --- | --- | --- | --- |
| `<p>` | block | Paragraph | Body text |
| `<h1>–<h6>` | block | Section titles | Page structure |
| `<span>` | inline | None | Styling parts of text |
| `<strong>` | inline | Strong importance | Bold meaning text |
| `<em>` | inline | Emphasis | Italic meaning text |

* * *

📝 Quick Example Combining All
==============================
```html
<h1>Welcome to My Blog</h1>

<p>
    This is a simple blog where I share my 
    <em>thoughts</em> and <strong>important lessons</strong>.
</p>

<p>
    Today we talk about the tag 
    <span style="color: blue;">HTML text elements</span>.
</p>  
```
* * *

