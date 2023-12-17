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

## ぶつかったときに音を鳴らす

```c#
    public AudioClip se;

    void OnCollisionEnter(Collision collision)
    {
        AudioSource.PlayClipAtPoint(se, transform.position);
    }
```

鳴らしたい相手にスクリプトをアタッチ。se をインスペクタで指定。  
`AudioSource.PlayClipAtPoint` の第一引数は鳴らす音、第二引数は鳴らす位置（Vector3型）を指定。


## Objectを発生させる

```c#
public class Player : MonoBehaviour
{
    public GameObject tama;
    // Start is called before the first frame update
    void Start()
    {
        Instantiate(tama, transform.position, Quaternion.identity);
    }
```
prefabした tama をインスペクタで発生元に指定する。  
`Instantiate(tama, transform.position, Quaternion.identity);`
Instantiate でオブジェクト（クローン）を発生させる。第二引数が発生させる場所、第三引数が回転（向き）。  
`transform.position` はアタッチした先のオブジェクトの現在位置。  
`Quaternion.identity`は、ワールドか、親の軸に揃える。  