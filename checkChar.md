# CheckChar

## Contain

```golang
match, _ := regexp.MatchString("[a-z]+", user.Password) //小寫
match, _ := regexp.MatchString("[A-Z]+", user.Password) //大寫
match, _ := regexp.MatchString("[0-9]+", user.Password) //數字
match, _ := regexp.MatchString("[^a-zA-Z0-9]+", user.Password) //特殊字元
```