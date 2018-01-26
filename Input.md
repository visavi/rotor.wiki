```html
<div class="form-group{{ hasError('email') }}">
    <label for="inputEmail">Email:</label>
    <input class="form-control" name="email" id="inputEmail" maxlength="50" value="{{ getInput('email') }}" required>
    {!! textError('email') !!}
</div>
```