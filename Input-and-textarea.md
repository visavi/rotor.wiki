```html
<div class="form-group{{ hasError('email') }}">
    <label for="email">Email:</label>
    <input class="form-control" name="email" id="email" maxlength="50" value="{{ getInput('email') }}" required>
    <div class="invalid-feedback">{{ textError('email') }}</div>
</div>

<div class="form-group{{ hasError('text') }}">
    <label for="text">Описание:</label>
    <textarea class="form-control markItUp" rows="10" id="text" name="text" required>{{ getInput('text') }}</textarea>
    <div class="invalid-feedback">{{ textError('text') }}</div>
</div>

```