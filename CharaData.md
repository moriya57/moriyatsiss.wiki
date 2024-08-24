<li><strong>キャラクターデータについて</strong></li>
<p>
主なファイル形式はモデルで .fbx。テクスチャは .pngです。<br>
キャラクターを構成するデータを大別すると
<a href="https://github.com/moriya57/moriyatsiss/wiki/CharaData-Head">頭</a>、
<a href="https://github.com/moriya57/moriyatsiss/wiki/CharaData-Body">体</a>、
<a href="https://github.com/moriya57/moriyatsiss/wiki/CharaData-Hair">髪</a>、
<a href="https://github.com/moriya57/moriyatsiss/wiki/CharaData-Cloth">衣装</a>、
<a href="#CharaData-Accessory">アクセサリー</a>
になります。
<br>
制作したデータをプレハブにして使用します。プレハブにはコンポーネント/オブジェクト/メッシュ/マテリアル/シェーダーが含まれています。
<br>
</p>

***

<li><strong><a id="CharaData-Accessory">キャラクターのアクセサリーの情報</a></strong></li>
キャラクターの体や頭のジョイント各階層にある　a_n_***　に子付けして、色と柄と位置を変更できるようにしたデータ。<br>
着ける位置で種類分けし、頭、髪、顔、首、胴、腰、腕、手、脚に分かれています。<br>
制作期間とデータサイズはモデル次第ですが基本は１～２日以内。ポリゴン数は5000以内。シンプルな指輪なら半日で、エフェクト付きなら3日以上等。<br>