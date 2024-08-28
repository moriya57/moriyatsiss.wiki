<li><strong>キャラクターデータについて</strong></li>
<p>
主なファイル形式はモデルで .fbx。テクスチャは .pngです。<br>
キャラクターを構成するデータを種類別すると
<a href="#CharaData-Head">頭</a>、
<a href="#CharaData-Body">体</a>、
<a href="#CharaData-Hair">髪</a>、
<a href="#CharaData-Cloth">衣装</a>、
<a href="#CharaData-Accessory">アクセサリー</a>
になります。
<br>
制作したデータをプレハブにして使用します。プレハブにはコンポーネント/オブジェクト/メッシュ/マテリアル/<a href="#CharaData-Shader">シェーダー</a>が含まれています。
<br>
</p>

***

<li><strong><a id="CharaData-Accessory">アクセサリーデータ情報</a></strong></li>
キャラクターの体や頭のジョイント各階層にある　a_n_***　に子付けして、色と柄と位置を変更できるようにしたデータ。<br>
着ける位置で種類分けし、頭、髪、顔、首、胴、腰、腕、手、脚に分かれています。<br><br>
制作期間とデータサイズはモデル次第ですが基本は１～２日以内。ポリゴン数は4000以内。シンプルな指輪なら半日で、エフェクト付きなら3日以上等。<br>
使用シェーダーは通常 <a href="#CharaData-Shader">lif_main_acs</a> で、半透明パーツは <a href="#CharaData-Shader">lif_main_acs_alpha</a> です。
<strong>半透明のレンダーキュー設定は3007~3009。</strong><br>
原則１オブジェクト１マテリアルなので不透明と透明パーツが両方ある場合はオブジェクトを複数に分けてください。(眼鏡フレームとレンズは別オブジェクト。)<br>

***

<li><strong><a id="CharaData-Cloth">衣装データ情報</a></strong></li>
キャラクターの体に部位毎に種類別されたデータです。<br>
着ける位置で種類分けし、トップス、ボトムス、ブラ、ショーツ、パンスト、靴下、靴、手袋 に分かれています。<br><br>
制作期間はトップスとボトムス合わせて３～５日程。ポリゴン数は6000程。<br>
水着上下なら２日で、全身(４部位)１セットは１０日以上等。<br>
使用シェーダーは通常 <a href="#CharaData-Shader">lif_main_cloth</a> で、半透明パーツは <a href="#CharaData-Shader">lif_main_cloth_alpha</a> です。<br>
<strong>半透明のレンダーキュー設定はブラ・ショーツ3000、パンスト3001、靴下3002、トップス・ボトムス3004~3006。</strong><br>
原則１オブジェクト１マテリアルなので不透明と透明パーツが両方ある場合はオブジェクトを複数に分けてください。<br>

***

<li><strong><a id="CharaData-Shader">キャラクターのシェーダー情報</a></strong></li>
種類毎に使用するシェーダーは決まっています。
<a href="#CharaData-Head">頭</a>、
<a href="#CharaData-Body">体</a>、
<a href="#CharaData-Hair">髪</a>、
<a href="#CharaData-Cloth">衣装</a>、
<a href="#CharaData-Accessory">アクセサリー</a>

***

レンダーキューを部位毎に適した設定をする必要があります。カメラのより手前にあるオブジェクト程高い設定値になります。<br>
シェーダータイプでレンダーキューの基準値が違い、透明シェーダーは3000が基準です。
<aside>
<table>
  <caption>
   データ種類毎のレンダーキュー
  </caption>
 <thead>
    <tr>
      <th scope="col">種類</th>
      <th scope="col">設定</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">体と頭</th>
      <td>~2450</td>
    </tr>
    <tr>
      <th scope="row">後髪</th>
      <td>2000</td>
    </tr>
    <tr>
      <th scope="row">前髪</th>
      <td>2850</td>
    </tr>
    <tr>
      <th scope="row">ブラ・ショーツ</th>
      <td>3001</td>
    </tr>
    <tr>
      <th scope="row">パンスト</th>
      <td>3002</td>
    </tr>
    <tr>
      <th scope="row">靴下</th>
      <td>3003</td>
    </tr>
    <tr>
      <th scope="row">トップス・ボトムス</th>
      <td>3004~3006</td>
    </tr>
    <tr>
      <th scope="row">アクセサリ</th>
      <td>3007~3009</td>
    </tr>
  </tbody>
</table>
</aside>

***

<table>
  <caption>
   キャラデータ種類毎のシェーダー
  </caption>
  <thead>
    <tr>
      <th scope="col">種類</th>
      <th scope="col">通常</th>
      <th scope="col">透明</th>
      <th scope="col">通常ローポリ</th>
      <th scope="col">透明ローポリ</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">頭</th>
      <td>lif_main_skin_head</td>
      <td>---</td>
      <td>lif_main_skin_head_low</td>
      <td>---</td>
    </tr>
    <tr>
      <th scope="row">体</th>
      <td>lif_main_skin_body</td>
      <td>---</td>
      <td>lif_main_skin_body_low</td>
      <td>---</td>
    </tr>
    <tr>
      <th scope="row">髪</th>
      <td>lif_main_hair</td>
      <td>---</td>
      <td>lif_main_hair_low</td>
      <td>---</td>
    </tr>
    <tr>
      <th scope="row">衣装</th>
      <td>lif_main_cloth</td>
      <td>lif_main_cloth_alpha</td>
      <td>lif_main_cloth_low</td>
      <td>lif_main_cloth_alpha_low</td>
    </tr>
    <tr>
      <th scope="row">靴下</th>
      <td>lif_main_cloth_socks</td>
      <td>lif_main_cloth_socks_alpha</td>
      <td>lif_main_cloth_low</td>
      <td>lif_main_cloth_alpha_low</td>
    </tr>
    <tr>
      <th scope="row">アクセサリ</th>
      <td>lif_main_acs</td>
      <td>lif_main_acs_alpha</td>
      <td>lif_main_acs_low</td>
      <td>lif_main_acs_alpha_low</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">---</th>
      <td>---</td><td>---</td><td>---</td><td>---</td>
    </tr>
  </tfoot>
</table>

***

<li><strong><a id="#CharaData-ShaderWord">シェーダー名詞</a>について ~よく使われるシェーダーの機能の名称と単語~ </strong></li>


<li>flip book       UV  　テクスチャを分割してアニメーション等に用いる</li>
<li>vertex color    Color 頂点カラーを取得</li>
