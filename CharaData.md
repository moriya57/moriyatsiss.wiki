<li><strong>キャラクターデータについて</strong></li>
<p>
主なファイル形式はモデルで .fbx。テクスチャは .pngです。<br>
キャラクターを構成するデータを大別すると
<a href="#CharaData-Head">頭</a>、
<a href="#CharaData-Body">体</a>、
<a href="#CharaData-Hair">髪</a>、
<a href="#CharaData-Cloth">衣装</a>、
<a href="#CharaData-Accessory">アクセサリー</a>
になります。
<br>
制作したデータをプレハブにして使用します。プレハブにはコンポーネント/オブジェクト/メッシュ/マテリアル/シェーダーが含まれています。
<br>
</p>

***

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

<li><strong><a id="CharaData-Accessory">キャラクターのアクセサリー情報</a></strong></li>
キャラクターの体や頭のジョイント各階層にある　a_n_***　に子付けして、色と柄と位置を変更できるようにしたデータ。<br>
着ける位置で種類分けし、頭、髪、顔、首、胴、腰、腕、手、脚に分かれています。<br>
制作期間とデータサイズはモデル次第ですが基本は１～２日以内。ポリゴン数は4000以内。シンプルな指輪なら半日で、エフェクト付きなら3日以上等。<br>
使用シェーダーは通常 <a href="#CharaData-Shader">lif_acs_main</a> で、半透明パーツは <a href="#CharaData-Shader">lif_acs_main_alpha</a> です。<br>
原則１オブジェクト１マテリアルなので不透明と透明パーツが両方ある場合はオブジェクトを複数に分けてください。(眼鏡フレームとレンズは別オブジェクト。)<br>


***

<li><strong><a id="CharaData-Shader">キャラクターのシェーダー情報</a></strong></li>