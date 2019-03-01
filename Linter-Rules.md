# Linter Configuration

Default configuration is provided as blueprint:

```js
{
  rules: {
    "emoji-from-type": true,
    "emoji-known": true,
    "emoji-require": false,
    "spaces-between": true,
    "subject-case": [2, { case: "sentence-case" }],
    "header-full-stop": [2, { never: true }],
    "header-max-length": false
  }
}
```

## List of available rules

#### `emoji-from-type`

Replaces conventional commit types (i.e. `fix`) with emojis.

```js
"emoji-from-type": true
```

#### `emoji-require`

Ensures emoji is provided.

```js
"emoji-require": true
```

#### `header-full-stop`

Force or disable full stop for the header. 

*Args:*

- `never`: `true` to enforce missing full stop.

```js
"header-full-stop": [2, { never: true }]
```

#### `header-max-length`

Limits max header length.

*Args:*

- `max`: `Number` maximum header length in characters

```js
"header-max-length": [2, { max: 72 }]
```