# Mobile first design

[Funda site ](https://smolgeorgie.github.io/the-startup-responsive-interactieve-website/)

![opera_fyyZRX7EJz](https://github.com/smolgeorgie/the-startup-responsive-interactieve-website/assets/144005439/79e4edbf-217b-47f0-b626-0b64eaa91b45)

## Code

[Mobile first CSS code](https://github.com/smolgeorgie/the-startup-responsive-interactieve-website/blob/8d4c85eb6b36eb4252226e05ec5b699b250e1c50/styles/style.css#L19-L374)

# Codes

[HTML code Funda](https://github.com/smolgeorgie/the-startup-responsive-interactieve-website/blob/main/index.html)

[CSS code Funda](https://github.com/smolgeorgie/the-startup-responsive-interactieve-website/blob/main/styles/style.css)

[JavaScript code Funda](https://github.com/smolgeorgie/the-startup-responsive-interactieve-website/blob/main/script/main.js)

## Interaction

As for my JavaScript, it gives signals to turn '+ Lees meer beschrijving', into -Lees minder beschrijving'. This is my interaction that I have implemented into my page. The reason for this interaction, is because you couldn't work the text back in, after expanding it. 

### JS Code

```js
document.addEventListener('DOMContentLoaded', function () {
  var articles = document.querySelectorAll('.readmore');
  var buttons = document.querySelectorAll('.toggle');

  for (var i = 0; i < articles.length; i++) {
    // Initially hide all but the first paragraph
    var paragraphs = articles[i].querySelectorAll('p');
    for (var j = 1; j < paragraphs.length; j++) {
      paragraphs[j].style.display = 'none';
    }

    buttons[i].addEventListener('click', function () {
      var article = this.closest('.readmore');
      var paragraphs = article.querySelectorAll('p');

      if (this.textContent === '+ Lees meer beschrijving') {
        for (var j = 1; j < paragraphs.length; j++) {
          paragraphs[j].style.display = 'block';
        }
        this.textContent = '- Lees minder beschrijving';
      } else {
        for (var j = 1; j < paragraphs.length; j++) {
          paragraphs[j].style.display = 'none';
        }
        this.textContent = '+ Lees meer beschrijving';
      }
    });
  }
});
```