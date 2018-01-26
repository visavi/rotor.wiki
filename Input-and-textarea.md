```html
<div class="form-group{{ hasError('email') }}">
    <label for="email">Email:</label>
    <input class="form-control" name="email" id="email" maxlength="50" value="{{ getInput('email') }}" required>
    {!! textError('email') !!}
</div>

<div class="form-group{{ hasError('text') }}">
    <label for="markItUp">Описание:</label>
    <textarea class="form-control" id="markItUp" rows="10" name="text" required>{{ getInput('text') }}</textarea>
    {!! textError('text') !!}
</div>

```