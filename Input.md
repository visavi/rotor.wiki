```html
<div class="form-group{{ hasError('email') }}">
    <label for="email">Email:</label>
    <input class="form-control" name="email" id="email" maxlength="50" value="{{ getInput('email') }}" required>
    {!! textError('email') !!}
</div>
```