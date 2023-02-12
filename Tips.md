## アクセストークンのインテグリティレベルを調べるコード
![image](https://user-images.githubusercontent.com/110430286/205479813-9fd5e544-1984-4305-9abb-7b1628fd047c.png)
![image](https://user-images.githubusercontent.com/110430286/205479839-10c94e9e-1f1b-4b75-b748-6cadf4fe395f.png)

## PEBを利用したwindowsAPIアドレスの取得方法
![image](https://user-images.githubusercontent.com/110430286/218240809-b4906eab-5bd1-4841-850b-cc5db19fddeb.png)
![image](https://user-images.githubusercontent.com/110430286/218240820-005dc3eb-66e3-4ddb-9b38-d67080f3ab8f.png)
![image](https://user-images.githubusercontent.com/110430286/218240834-f7409e68-24fa-4418-9bc9-e7982e0aa60f.png)
![image](https://user-images.githubusercontent.com/110430286/218240844-a92eaa14-20a4-46eb-b963-28c4f97c8986.png)
![image](https://user-images.githubusercontent.com/110430286/218240860-127daab8-d20d-4d4e-99a3-59e80822296d.png)
![image](https://user-images.githubusercontent.com/110430286/218240778-a5161fd8-1b29-4173-8266-77eec4ce15b2.png)
![image](https://user-images.githubusercontent.com/110430286/218240934-65f76937-c07b-4358-8b36-b1ed8c36d5ee.png)

## シェルコードを解析する際のGhidraとデバッガのセッティング
* シェルコードのダンプを取得する。基本的にシェルコードは動的に確保されたRWXメモリに展開されるので、該当メモリをProcessHackerでダンプするのが楽
* シェルコードのエントリポイントでデバッガをブレークした状態で、VMWareスナップショットを撮る
* シェルコードのダンプをGhidraに読み込む際に、ProcessHackerでダンプした際のベースアドレスにロードすると、Ghidraとデバッガのアドレスが一致して解析しやすくなる