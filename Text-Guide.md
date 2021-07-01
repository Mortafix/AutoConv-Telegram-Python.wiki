You can specified the message for every state in a dictionary or in an external file (suggested).  
Following, you can find an example for every method supported.
> Check out this example: [texts.py](https://github.com/Mortafix/AutoConv-Telegram-Python/blob/master/examples/texts.py)

## Example of usage
Given these simple states:
```python
# states
first = State("first", back_button=False)
another = State("another")
end = State("end")
```

### Dictionary
```python
texts = {
    "first": "This is the first message",
    "another": "This is another message",
    "end": "This is the final message",
}
Conversation(first, state_messages=texts)
```

### JSON
Given this JSON file `texts.json`:
```json
{
    "first": "This is the first message",
    "another": "This is another message",
    "end": "This is the final message",
}
```
```python
Conversation(first, state_messages="texts.json")
```

### YAML
Given this YAML file `texts.yaml`:
```yaml
first: "This is the first message"
another: "This is another message"
end: "This is the final message"
```
```python
Conversation(first, state_messages="texts.yaml")
```

### TOML
Given this TOML file `texts.toml`:
```toml
first = "This is the first message"
another = "This is another message"
end = "This is the final message"
```
```python
Conversation(first, state_messages="texts.toml")
```