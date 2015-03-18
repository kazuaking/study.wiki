# class

## new instance

### ruby

```ruby
hoge = Hoge.new
```

### java

```java
Hoge hoge = new Hoge();
```

### php



```php
$hoge = new Hoge();
```


## make class

### ruby

```ruby
class Person
  def name
    @name
  end

  def name=(name)
    @name = name
  end
end
```

```ruby
  #　NOTE: 以下の書き方で自動に作成してくれる 
  attr_accessor :name     # プロパティnameの（getter/setter）
  attr_reader :name       # プロパティnameの（getterのみread only的な使い方）
  attr_writer :name       # プロパティnameの（setterのみwrite only的な使い方）
```


```ruby
class Person
  attr_accessor :name
end
```

これだけ！

### java

```java
public class Person {
    private int name;

    public int getName() {
        return name;
    }
    public void setName(int name) {
        this.name = name;
    }
}
```


### php

```php
<?php
class Person{
    private $name;

    public function get_name($name){
        return $this->name;
    }

    public function set_name($name){
        $this->name = $name;
    }
}
?>
```



***

# module

### クラスへinclude

```ruby
module Greet
  def hi
    "hi!"
  end
end

class Person
  include Greet #Greetモジュールをincludeする
end

person = Person.new
person.hi  # => "hi!"
```

## モジュールファンクション

```ruby
module Greet
  def hi
    "hi!"
  end
  module_function :hi
end
Greet::hi  # => "hi!"
Greet.hi  # => "hi!" # これでも呼べるが::の方が推奨されている
```
