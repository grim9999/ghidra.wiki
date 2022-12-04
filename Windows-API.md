# アクセストークン
##  OpenProcessToken

`BOOL OpenProcessToken(
  [in]  HANDLE  ProcessHandle,
  [in]  DWORD   DesiredAccess,
  [out] PHANDLE TokenHandle
);`
> DesiredAccessにTokenに対して行いたい操作を指定する
> 関数が成功すると戻り値は 0 以外、失敗すると0を返す。

* DesiredAccess
`//Use these for DesiredAccess
    public const UInt32 STANDARD_RIGHTS_REQUIRED = 0x000F0000;
    public const UInt32 STANDARD_RIGHTS_READ = 0x00020000;
    public const UInt32 TOKEN_ASSIGN_PRIMARY = 0x0001;
    public const UInt32 TOKEN_DUPLICATE = 0x0002;
    public const UInt32 TOKEN_IMPERSONATE = 0x0004;
    public const UInt32 TOKEN_QUERY = 0x0008;
    public const UInt32 TOKEN_QUERY_SOURCE = 0x0010;
    public const UInt32 TOKEN_ADJUST_PRIVILEGES = 0x0020;
    public const UInt32 TOKEN_ADJUST_GROUPS = 0x0040;
    public const UInt32 TOKEN_ADJUST_DEFAULT = 0x0080;
    public const UInt32 TOKEN_ADJUST_SESSIONID = 0x0100;
    public const UInt32 TOKEN_READ = (STANDARD_RIGHTS_READ | TOKEN_QUERY);
    public const UInt32 TOKEN_ALL_ACCESS = (STANDARD_RIGHTS_REQUIRED | TOKEN_ASSIGN_PRIMARY |
        TOKEN_DUPLICATE | TOKEN_IMPERSONATE | TOKEN_QUERY | TOKEN_QUERY_SOURCE |
        TOKEN_ADJUST_PRIVILEGES | TOKEN_ADJUST_GROUPS | TOKEN_ADJUST_DEFAULT |
        TOKEN_ADJUST_SESSIONID);
    Source: Link to ''http://groups.google.com/group/microsoft.public.dotnet.general/browse_thread/thread/5742d50ec2e9f798/c702b8d7771f9016lnk=st&q=OpenProcessToken+0x00020000&rnum=1&hl=en#c702b8d7771f9016''`

## AdjustTokenPrivileges

`BOOL AdjustTokenPrivileges(
  [in]            HANDLE            TokenHandle,
  [in]            BOOL              DisableAllPrivileges,
  [in, optional]  PTOKEN_PRIVILEGES NewState,
  [in]            DWORD             BufferLength,
  [out, optional] PTOKEN_PRIVILEGES PreviousState,
  [out, optional] PDWORD            ReturnLength
);`
> tokenHandleはTOKEN_ADJUST_PRIVILEGES特権を持っている必要がある
> 関数が成功すると、0 以外の値が返る。

## GetTokenInformation

`BOOL GetTokenInformation(
  [in]            HANDLE                  TokenHandle,
  [in]            TOKEN_INFORMATION_CLASS TokenInformationClass,
  [out, optional] LPVOID                  TokenInformation,
  [in]            DWORD                   TokenInformationLength,
  [out]           PDWORD                  ReturnLength
);`
> プロセスはTOKEN_QUERY特権を持っている必要がある

# ファイル/フォルダ
## SHGetFolderPath
> CSIDL値から、対応するフォルダのパス名を取得する。

> CSIDL値一覧は[こちら](http://chokuto.ifdef.jp/urawaza/prm/CSIDL.html)

![image](https://user-images.githubusercontent.com/110430286/205481517-f0619b22-0904-4c31-bfec-334cf77a352f.png)

## GetFileAttributes
> ファイルの属性を取得する。
> 戻り値はDWORD型で、各属性がフラグで設定されている。フラグ一覧は[こちら](https://learn.microsoft.com/ja-jp/windows/win32/fileio/file-attribute-constants)
