# 設計
HTML/CSS/JS、Canvas 2Dを基本としWebGLは任意。キャラ固有処理は素材・JSONに分離。MuseのAPI・画像・動画・透過・メモリ制約は実機検証まで未確定。
状態: 通常待機、別ポーズ待機、専用遷移クリップ。待機は呼吸・瞬き・髪・視線。表情は口・目・眉を含むキーフレーム。大きなポーズは専用動画を優先し、単純フェードは採用しない。途中切替は安全な接続点または逆再生を検証する。
エディター: 画角、XY、拡大率、背景、縦横比、速度、シーク、停止、逆再生、ループ、JSON入出力。スマホで絵と操作を近接。
技術候補: https://github.com/shitagaki-lab/see-through (分割)、https://github.com/852wa/Anime2.5DRig (リグ)、https://github.com/shinshin86/psd-motion-lab (方向別動作)。ライセンス・環境・資源は採用前に再確認。Runway等は制作時のみ、実行時依存なし。
