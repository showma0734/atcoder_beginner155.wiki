# 4/10

## 問A: Poor

*問題 => https://atcoder.jp/contests/abc155/tasks/abc155_a

*コード => https://github.com/showma0734/atcoder_beginner155/blob/master/A.rb

```
def valid?(a, b, c)
  return false unless [a, b, c].all?{|obj| obj.is_a?(Integer)}
  return false if [a, b, c].any?{|num| num < 1 || num > 9}
  true
end

def poor(a, b, c)
  return nil unless valid?(a, b, c)
  return "NO" if a == b && a == c
  a == b || b == c || a == c ? "YES" : "NO"
end
```

* 3つが全て同じ場合と2つだけが同じ場合に違う出力をするところ、無理やり感がある。

## 問B: Papers, Please

*問題 => https://atcoder.jp/contests/abc155/tasks/abc155_b

*コード => https://github.com/showma0734/atcoder_beginner155/blob/master/B.rb

```
def valid?(n, arr)
  return false unless n.is_a?(Integer)
  return false unless arr.is_a?(Array)
  return false unless arr.all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 100
  return false if arr.all?{|num| num < 1 || num > 1000}
  return false if n != arr.size
  true 
end

def papers(n, arr)
  return nil unless valid?(n, arr)
  evens = arr.select{|num| num.even?}
  return "DENIED" if evens.size == 0
  return "APPROVED" if evens.all?{|e| e % 3 == 0} || evens.all?{|e| e % 5 == 0}
  return "APPROVED" if evens.any?{|e| e % 3 == 0} && evens.any?{|e| e % 5 == 0}
  "DENIED"
end

```
* 3だけと5だけのパターンと3と5どちらも用いるパターンの書き分けで少し迷った。無理やり感があるので、もう少し省略できそう。

## 問C: Poll

*問題 => https://atcoder.jp/contests/abc155/tasks/abc155_c

*コード =>  https://github.com/showma0734/atcoder_beginner155/blob/master/C.rb

```
def valid?(n,arr)
  return false unless n.is_a?(Integer)
  return false unless arr.all?{|obj| obj.is_a?(String)}
  return false if n < 1 || n > 2*10**5
  return false if arr.any?{|str| str != str.downcase}
  return false if arr.any?{|str| str.upcase == str.downcase}
  return false if arr.any?{|str| str.size < 1 || str.size > 10}
  true
end

def poll(n, arr)
  return nil unless valid?(n, arr)
  cnt = Hash.new(0)
  arr.each{|a| cnt[a] += 1}
  max_cnt = cnt.values.max
  cnt.select{|k, v| v == max_cnt}.keys.sort
end

```

* Hash.new(0)でoffset変数を用いた空のハッシュを作り、ループでcnt[a]で値を数える書き方は、他者のコードを参考にしたが、values,keysのメソッドも使えるので非常に便利。使っていきたい。
