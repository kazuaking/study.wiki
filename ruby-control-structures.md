# if

```ruby
if 'hoge'.length > 3
 puts 'fuga'
else
 puts 'piyo'
end
# 表示 'fuga'
# => nil
```

```ruby
foo = if 'hoge'.length > 3
        'fuga'
      else
        'piyo'
      end
# => 'fuga'
puts foo
# 表示 'fuga'
```


```ruby
puts 'hoge'.length > 3 ? 'fuga' : 'puyo'
# 表示 'fuga'
# => nil
```


# loop

## for 

```rb
# for
list = [1, 2, 5, 13, 21]
for item in list
  puts item
end
1
2
5
13
21
=> [1, 2, 5, 13, 21]  # listが返る
```


## while
## each