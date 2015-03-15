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
list = [1, 2, 3, 5, 8]
for item in list
  puts item
end
1
2
3
5
8
#=> [1, 2, 3, 5, 8]  # listが返る
```


## while
## each/map

```rb
list.each do |item|
  puts item
end
1
2
3
5
8
#=> [1, 2, 3, 5, 8]
```

```rb
list.each { |item| puts item }
1
2
3
5
8
#=> [1, 2, 3, 5, 8]
```

```rb
list.map do |item|
  item.to_s
end
#=> ["1", "2", "3", "5", "8"]
```

```rb
list.map { |item| item.to_s }
#=> ["1", "2", "3", "5", "8"]
```

```rb
list.map(&:to_s)
#=> ["1", "2", "3", "5", "8"]
```
