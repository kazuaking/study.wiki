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