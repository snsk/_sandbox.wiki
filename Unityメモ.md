Unityのメモ



## 何かと衝突したときのイベントハンドラ

```c#
private void OnCollisionEnter(Collision collision)
{
    Destroy(gameObject);   
}
```

特定の何かと衝突したときだけ処理を行う場合、その特定の対象にタグをつけて  
`if (collision.gameObject.CompareTag("tagname"))` で分岐させる
