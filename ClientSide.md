- [Bootstrap validation](https://getbootstrap.com/docs/5.0/forms/validation/)

- Add `novalidate` and a class to the form

```html
<form action="/campgrounds" method="POST" novalidate class="validate-form">
```

- Add `required` to each input and a feedback text (optional)

```html
<input class="form-control" type="text" id="title" name="campground[title]" required>
<div class="valid-feedback">Looks good!</div>
```

- Add js script (from bootstrap) and update querySelector with the form class

```js
        // Example starter JavaScript for disabling form submissions if there are invalid fields
        (function () {
          'use strict'
        
          // Fetch all the forms we want to apply custom Bootstrap validation styles to
          const forms = document.querySelectorAll('.validate-form')
        
          // Loop over them and prevent submission
          Array.from(forms)
            .forEach(function (form) {
              form.addEventListener('submit', function (event) {
                if (!form.checkValidity()) {
                  event.preventDefault()
                  event.stopPropagation()
                }
        
                form.classList.add('was-validated')
              }, false)
            })
        })()
```
