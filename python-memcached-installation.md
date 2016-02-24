# memcached 파이썬 라이브러리 설치 및 사용 예제
## 설치
`$> sudo apt-get install python-memcache`

## 예제
```python
import memcache
mc = memcache.Client(['127.0.0.1:11211'], debug=0)   # memcached가 주로 11211 포트를 사용 함

mc.set("some_key", "Some value")
value = mc.get("some_key")

mc.set("another_key", 3)

value = mc.get("another_key")
print(value)
mc.delete("another_key")

mc.set("key", "1")   # note that the key used for incr/decr must be a string.
mc.incr("key")
mc.incr("key")
mc.incr("key")
mc.incr("key")
#mc.decr("key")
value=mc.get("key")
print(value)
```