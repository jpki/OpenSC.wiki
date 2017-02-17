JPKIカードドライバの利用方法

# pkcs15-tool の利用方法

* pkcs15オブジェクトをダンプ

~~~
$ pkcs15-tool -D
~~~

* 認証用証明書を表示
~~~
$ pkcs15-tool -r 1
~~~

* 署名用証明書を表示
~~~
$ pkcs15-tool -r 2 -a 2 --verify-pin
~~~

* 認証用CA証明書を表示
~~~
$ pkcs15-tool -r 3
~~~

* 署名用CA証明書を表示
~~~
$ pkcs15-tool -r 4
~~~

# pkcs11-tool の利用方法
* スロット一覧表示
~~~
$ pkcs11-tool -L
~~~
