## Function
* 最初の関数を取得する

`FunctionDB getFirstFunction()`

* 次の関数を取得する

`FunctionDB getFunctionAfter(FunctionDB)`

* 関数の最初のアドレスを取得する

`Address FunctionDB.getEntryPoint()`

* 特定のアドレスが含まれている関数を取得する

`FunctionDB getFunctionContaining(Address)`

## データ操作
* 特定のアドレスにある命令を取得する

`InstructionDB getInstructionAt(Address)`

* 次の命令を取得する

`InstructionDB InstructionDB.getNext()`

* 命令があるアドレスを取得する

`Address InstructionDB.getAddress()`

* アドレスを数値として扱う

`long Address.getOffset()`

* 命令のニーモニック（オペコード）を取得する

`unicode InstructionDB.getMnemonicString()`

* 命令のオペランドを取得する

`array.array InstructionDB.getOpObjects(index)`

`ex) mov EBP-4, 0x10 の場合、InstructionDB.getObjects(0)[1] で-4が取得される`

* 特定のバイト列が存在するアドレスを取得する

`Address[] findBytes(None, pattern, 0)`

`patternは '\xe8.{4}\x83\xc4\x10\x8b.{2}' のように16進数文字列で記載し、正規表現が使える`