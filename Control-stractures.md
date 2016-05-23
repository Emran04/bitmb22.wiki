পিএইচপি স্ক্রিপ্ট লেখা হয় ধারাবাহিক ভাবে, এক স্টেইটমেন্ট এর পর এক স্টেইটমেন্ট ।
কিন্তু আমরা কন্ট্রোল স্ট্রাকচার এর মাধ্যমে সেটা নিয়ন্ত্রণ করতে পারি ।

স্টেইটমেন্ট কে আমরা কোড ব্লক ( কোড ব্লক হচ্ছে দ্বিতীয় বন্ধনী এর মধ্যে থাকা স্টেটমেন্ট এর সমষ্টি যা এক সাথে রান করবে ) এর মাধ্যমে ভাগ করে ফেলতে পারি এবং সে অনুযায়ী রান করতে পারি । এটি করার জন্য আমরা কন্ট্রোল স্ট্রাকচার ব্যবহার করব ।

কন্ট্রোল স্ট্রাকচার সাধারনত দুই ধরনের হতে পারে কন্ডিশনাল এবং লোপ ।

## Conditional

কন্ডিশনাল এর মধ্যে আছে।

1. if
2. if..else..
3. if..else if...else..
4. switch

#### if

কোন একটা স্টেটমেন্ট সত্যি হলে এই ব্লক এর কোড গুলো রান করবে ।

যেমন আমরা যদি চেক করি 5 সংখ্যাটি 10 এর চাইতে ছোট কিনা এবং ছোট হলে কোড ব্লক রান করবে ।
```php
$a = 5;

if( $a < 10 ) {
  echo "a is less then 10";
}
```

output:
```
a is less then 10
```

#### if..else..

আমরা if ব্লক এর পর আর একটি else ব্লক যোগ করতে পারি যেটা if ব্লক সত্যি না হলে রান করবে।

যেমন:

```php
$a = 15;

if( $a < 10 ) {
  echo "a is less then 10";
} else {
  echo "a is grater then 10";
}
```

output:
```
a is grater then 10
```

#### if..elseif..else..

আবার আমরা যদি চাই আরও কন্ডিশন যোগ করতে তাহলে else if ব্লক যোগ করব ।

```php
$a = 15;

if( $a < 10 ) {
  echo "a is less then 10";
} elseif ( $a == 15 ) {
  echo "a is equal to 15";
} else {
  echo "None of this";
}
```

output:
```
a is equal to 15
```
#### Switch

Switch if else এর মতই কাজ করে । যখন একটা ভেরিএবল কে বিভিন্ন ভেলুর সাথে তুলনা করতে হয় তখন আমরা switch ব্যবহার করতে পারি ।

যেমন:

```php
$i = 1;
switch ($i) {
    case 0:
        echo "i equals 0";
        break;
    case 1:
        echo "i equals 1";
        break;
    case 2:
        echo "i equals 2";
        break;
}
```
output:
```
i equals 1
```

## Loop

#### While loop

While loop এ যতক্ষণ পর্যন্ত কন্ডিশন সত্যি হবে ততক্ষণ পর্যন্ত ওই ব্লক এর কোড গুলো রান হতে থাকবে। আর যখন কন্ডিশন মিথ্যা হবে তখন লুপ শেষ হয়ে যাবে ।

যেমনঃ
```php
$i = 1;
while ($i <= 5) {
    echo $i++ . "<br>";
}
```
output:
```
1
2
3
4
5
```

#### For loop

```
for (expr1; expr2; expr3)
    statement
```

For loop স্টেটমেন্ট এর ক্ষেত্রে এটি তিনটি expression নিবে । exp1 লুপ শুরু হওয়ার সাথে সাথেই একবার execute হবে।
এর পর প্রত্যেক লুপ এর শুরুতে exp2 চেক করবে এটি true নাকি false । যদি true হয় তাহলে লুপ এ যাবে এবং কোড গুলো রান করবে ।
false হলে লুপ শেষ হয়ে যাবে ।
লুপ এর শেষ এ expr3 execute হবে।

```php
for ($i = 1; $i <= 5; $i++) {
    echo $i. "<br>";
}
```
output:
```
1
2
3
4
5
```
এর পর আমরা foreach লুপ নিয়ে আলোচনা করব । যেহেতু foreach লুপ অ্যারে নিয়ে কাজ করে তাই আমরা আগে অ্যারে সম্পর্কে জানব ।

## Array

অ্যারে হল আনেক গুলো ভেরিএবল এর সমষ্টি । আনেক গুলো ভেরিএবল key value আকারে এটিতে সেভ রাখা যায়।
অ্যারে এর key হতে পারে শুধু string আর integer । কিন্তু ভেলু যে কোন কিছু হতে পারে । একটি অ্যারে এর ভেলু আর একটি অ্যারেও হতে পারে।

তিন ধরনের অ্যারে আছেঃ

1. Indexed array
2. Associative array
3. Multidimensional array

#### Indexed Array

এই ধরনের অ্যারে তে শুধু ভেলু দেওয়া থাকবে key দেওয়া থাকবেনা । তবে key index আকারে assign হয়ে যাবে এবং তা শুরু হবে 0 থেকে ।
যেমনঃ

```php
$array = array("book", "pen", "table");
var_dump($array);
```
output:

```
array(3) {
  [0]=>
  string(4) "book"
  [1]=>
  string(3) "pen"
  [2]=>
  string(5) "table"
}
```

এই অ্যারে থেকে যদি কোন ভেলু অ্যাক্সেস করতে চাই তাহলে আমরা এভাবে করতে পারি।

```php
echo $array[0];
```
output
```
book
```

#### Associative Array

এই ধরনের অ্যারেতে আমরা key value assign করে দিতে পারি ।

যেমনঃ

```php
$arr = array(
  'math' => 80,
  'eng' => 90,
  'ban' => 95
);

var_dump($arr);
```
output
```
array(3) {
  ["math"]=>
  int(80)
  ["eng"]=>
  int(90)
  ["ban"]=>
  int(95)
}
```

এখন আমরা যদি এই অ্যারে থেকে কোন ভেলু অ্যাক্সেস করতে চাই তাহলে আমাদের দেওয়া key দিয়ে তা করতে পারি।
যেমনঃ

```php
echo $arr[math];
```

output
```
80
```

#### Multidimensional Array

আমরা অ্যারে এর কোন ভেলুতে আর একটি অ্যারে রাখতে পারি । সে ক্ষেত্রে একে আমরা Multidimensional Array বলব ।
যেমন আমরা যদি উপরের অ্যারেতে আরও একটি অ্যারে যোগ করি তাহলে এটি এরকম দেখাবে।
```php
$arr = array(
  'math' => 80,
  'eng' => 90,
  'ban' => 95
  'lab' => array(
	'phy' => 23,
	'chm' => 24
   )
);

var_dump($arr);
```
output
```
array(4) {
  ["math"]=>
  int(80)
  ["eng"]=>
  int(90)
  ["ban"]=>
  int(95)
  ["lab"]=>
  array(2) {
    ["phy"]=>
    int(23)
    ["chm"]=>
    int(24)
  }
}
```

এখানে lab key এর ভেলুতে আরো একটি অ্যারে আসাইন হয়েছে ।

আমরা যদি এই অ্যারেটি অ্যাক্সেস করতে চাই তাহলে এভাবে করতে পারি।

```php
var_dump($arr['lab']);
```
output
```
array(2) {
  ["phy"]=>
  int(23)
  ["chm"]=>
  int(24)
}
```

আবার ওই অ্যারে থেকে কোন ভেলু দেখতে চাইলে এভাবে দেখতে পারব।

```php
echo $arr['lab']['phy'];
```

output

```
23
```

## foreach Loop

foreach শুধু array এবং object ডাটা টাইপ এ কাজ করে ।
একটি অ্যারেতে যতটি ভেলু থাকবে এই লুপটি ততো বার গুরবে ।
যেমন আমরা যদি উপরের অ্যারে তে foreach লুপ চালাই তাহলে আমরা এর key আবং value প্রিন্ট করতে পারব।

```php
foreach ($arr as $sub => $num) {
  echo $sub . ' = ' . $num;
  echo '<br>';
}
```

output
```
math = 80
eng = 90
ban = 95
```

আবার আমরা যদি কোন key এর ভেলুতে আর একটি অ্যারে যোগ করি এবং foreach লুপ চালাই তাহলে ওই অ্যারে ভেলুটি echo করা যাবেনা, ওই অ্যারে কে আবার অ্যারে এর মত করে অ্যাক্সেস করতে হবে । আমরা যদি দ্বিতীয় অ্যারে এর ভেলু প্রিন্ট করতে চাই তবে is_array function ব্যবহার করে তা করতে পারি।

```php
$arr = array(
  'math' => 80,
  'eng' => 90,
  'ban' => 95,
  'lab' => array(
    'phy' => 23,
    'chm' => 24
  )
);


foreach ($arr as $sub => $num) {
  if ( is_array($num) ) {
    foreach ($num as $lab => $mrk) {
      echo 'Lab: ' . $lab. ' = ' . $mrk;
      echo '<br>';
    }
  } else {
    echo $sub . ' = ' . $num;
    echo '<br>';
  }
}
```

output
```
math = 80
eng = 90
ban = 95
Lab: phy = 23
Lab: chm = 24
```
