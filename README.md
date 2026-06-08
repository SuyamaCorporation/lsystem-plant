# L-system 植物パターン

Lindenmayer system（公理 + 書換ルール反復）+ タートルグラフィクス（F=前進+線描画 / +=右回転 / −=左回転 / [=push / ]=pop）で植物・フラクタルを 800×600 Canvas に描画する SPA。
プリセット 6 種（コッホ曲線・ペンローズ植物・木1・木2・シェルピンスキー三角形・雪片）。
カスタムルール編集（axiom / F の規則 / X の規則 / A=… B=… 形式 / 角度 / 世代数）対応。
バウンディングボックス自動計算で Canvas にフィット、線色は HSL hue スライダで指定。
PNG 書出（canvas.toDataURL + 一時 <a download>）+ プリセット選択を localStorage 保存。
