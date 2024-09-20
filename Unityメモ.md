Unityのメモ

## プレーヤー位置からボールを放り投げる

```cs
using UnityEngine;

public class BallSpawner : MonoBehaviour
{
    public GameObject spherePrefab; // 放り投げる球のプレハブ
    public float throwForce = 10f; // 投げる力
    public float upwardAngle = 30f; // 上方向への角度

    void Update()
    {
        if (Input.GetMouseButtonDown(0)) // 左クリック
        {
            // プレイヤーの位置とカメラの前方向を取得
            Vector3 playerPosition = transform.position;
            Vector3 throwDirection = Camera.main.transform.forward;

            // 上方向のベクトルを計算
            Vector3 upwardDirection = Quaternion.AngleAxis(upwardAngle, Camera.main.transform.right) * throwDirection;

            // 球を生成
            GameObject sphere = Instantiate(spherePrefab, playerPosition, Quaternion.identity);

            // 球に力を加える
            Rigidbody rb = sphere.GetComponent<Rigidbody>();
            rb.AddForce(upwardDirection * throwForce, ForceMode.Impulse);
        }
    }
}

```

## TMPの位置をカメラからみて固定する

Canvasを Main Camera の子要素に指定して、RenderModeを Screen Space - Camera にして、Render CameraにMainCameraを指定  
子要素のTMP TextのRect Transformで、左上など任意の位置を指定

## TMPを常に最前面に表示する

TMPはオブジェクトであるため、そのまま描画するとカメラ位置によってほかのオブジェクトに埋もれてしまう。  
shaderを `Distance Field Overlay` に指定すると、常に最前面に表示される。

## タイマー処理

Time.deltaTime は直前のフレームと現在のフレームの間で経過した時間を秒で返す。
```cs
    private float timer;
    private float timeLimit = 1f; //1秒おき
```

`timer += Time.deltaTime` でtimerに経過時間がたまっていく。`if(timer > timeLimit)` で N秒おき を表現できる

```cs
    void Update()
    {
        timer += Time.deltaTime;

        if(timer > timeLimit)
        {
            timer = 0;
            Debug.Log("1sec!");
        }
    }
```

## ランダムな周期的処理や、ヒット時の色替えをコルーチンで実装する

```c#
   private IEnumerator flashColorRedOnCollisionEnter()//プレーヤーの弾が当たったときに一瞬赤くするイベント
   {
       Color baseColor = GetComponent<Renderer>().material.color;
       GetComponent<Renderer>().material.color = Color.red;
       yield return new WaitForSecondsRealtime(0.08f);
       GetComponent<Renderer>().material.color = baseColor;
   }

   private IEnumerator bossTamaShot()//ランダム周期でボスが弾を撃つ
   {
       while(true) { 
           float shortDuration = Random.Range(0.05f, 1.5f);
           yield return new WaitForSecondsRealtime(shortDuration);
           Instantiate(enemyTama, transform.position + Vector3.back * 4f, Quaternion.identity);
       }
   }
```

後者はUpdateでもできるかも。

## ゲーム内でデータを共有する

1. ScriptableObject を定義する
2. アセットで create->Create ParameterTable としてデータオブジェクトを作る（GameDataなど任意の名前）
3. 利用先のシーンでスクリプトがアタッチされているオブジェクトに、データオブジェクトをアタッチする
4. public ParameterTable gameData; として、gameDataを利用する。3を忘れていると NullReferenceになる

※Canvasの子要素にあるTMPにデータを読み込もうとして、TMPがアタッチされておらず、同じくNullReferenceになるエラーを経験

ScriptableObjectの定義
```c#
using UnityEngine;

[CreateAssetMenu(menuName = "MyGame/Create ParameterTable", fileName = "ParameterTable")]
public class ParameterTable : ScriptableObject
{
    public string EndScreenString = "Game Clear";
    public int score = 0;
}
```

利用側
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;

public class TextScript : MonoBehaviour
{
    public TextMeshPro textObject;
    public static int score = 0;
    public ParameterTable gameData;

    // Start is called before the first frame update
    void Start()
    {
        score = 0;
    }

    // Update is called once per frame
    void Update()
    {
        textObject.text = "Score:" + score;
        gameData.score = score;

    }
}
```

## キーボードで選択できるメニュー

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class SelectMenu : MonoBehaviour
{
    public Button[] buttons; // UI Buttonの配列
    private int currentButtonIndex = 0;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {        // 矢印キー上下でボタンを移動

        if (Input.GetKeyDown(KeyCode.UpArrow))
        {
            SelectPreviousButton();
            Debug.Log("PressUp");
        }
        else if (Input.GetKeyDown(KeyCode.DownArrow))
        {
            SelectNextButton();
            Debug.Log("PressDown");
        }
    }
    public void ReStartGame()
    {
        SceneManager.LoadScene("SampleScene");
    }
    public void EndGame()
    {
        #if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
        #else
	    Application.Quit();
        #endif
    }
    private void SelectNextButton()
    {
        buttons[currentButtonIndex].Select();
        currentButtonIndex = (currentButtonIndex + 1) % buttons.Length;
        Debug.Log("Selected Button Index: " + currentButtonIndex);
    }

    private void SelectPreviousButton()
    {
        buttons[currentButtonIndex].Select();
        currentButtonIndex = (currentButtonIndex - 1 + buttons.Length) % buttons.Length;
        Debug.Log("Selected Button Index: " + currentButtonIndex);
    }

}
```

このスクリプトをアタッチした先のオブジェクトで、UIボタンを　public Button[] buttons;  この配列に設定しておく

## Objectを矢印キーで左右に動かす。少し傾かせる。

```cs
        if (Input.GetKey(KeyCode.RightArrow))
        {
            transform.position += Vector3.right * 0.02f;
            // 右に傾ける
            transform.rotation = Quaternion.Euler(0, 0, -10);
        }
        else if (Input.GetKey(KeyCode.LeftArrow))
        {
            transform.position += Vector3.left * 0.02f;
            // 左に傾ける
            transform.rotation = Quaternion.Euler(0, 0, 10);
        }
```

## Objectを自動で周期的に左右に動かす

```c#
    void Update()
    {
        transform.position = new Vector3(pos.x + Mathf.Sin(Time.time) * moveWidth, pos.y, pos.z);
    }
```

Vector3で新しい位置を指定。x, y, z、x軸に対して、正弦波の時間を指定し、それに、指定幅を掛ける。  
Vector3オブジェクトは、void Update() 関数が完了したときに破棄される。  

## 敵とボスをすべて倒したら、0.8秒待って、次のシーンに遷移する

```c#
    void Update()
    {
        if (GameObject.FindWithTag("Enemy") == null && GameObject.FindWithTag("Boss") == null)
        {
            StartCoroutine(mywait());
        }

    }
    private IEnumerator mywait() 
    {
        yield return new WaitForSecondsRealtime(0.8f);
        SceneManager.LoadScene("CleerScene");
    }
```

SceneManager.LoadScene("CleerScene");　を呼ぶとその時点でコルーチンが破棄されてしまうので、yield の後に　SceneManager.LoadScene("CleerScene");　を呼ぶこと！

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