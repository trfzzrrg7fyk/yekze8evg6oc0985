---
name: haikan-import
description: 会話に添付された・手元にある図面の PDF を配管拾い（MCP haikan）の工事に取り込む手順。「この PDF を配管拾いに入れて」「アップロードして」「工事を作って」と言われたら使う。
---

# PDF を配管拾いに取り込む

`haikan_import` を使う。足す先の工事を `project` で渡し、無ければ `name` で新しく作る。同じ PDF を二度入れても 1 つになる。上から順に試す:

1. **ファイルの参照で送る**: 道具の説明に「FILE REFERENCES」とあれば、その書き方（`sha256:<ハッシュ>:<絶対パス>`）で `pdf_base64` に入れる（Claude のアプリがファイルの中身を入れる。3MB まで）。base64 を自分で打たない。
2. **コード実行環境から送る**: `pdf_base64` を付けずに `haikan_import` を呼ぶと `upload_url_for_code` が返る（30 分・1 回だけ）。シェルやコード実行が使えるなら次で送る（200MB まで。日本語のファイル名は URL エンコードする）:
   `curl -sS -X PUT --data-binary @<ファイル> -H "Content-Type: application/pdf" -H "X-Filename: <名前>" "<upload_url_for_code>"`
   返事の JSON の `id` と `page_count` を確かめる。claude.ai では、会話に添付したファイルはコード実行環境の `/mnt/user-data/uploads/` にある。
   curl が `CONNECT tunnel failed, response 403` で失敗したら、送信先の許可に配管拾いのホストが入っていない。利用者に「claude.ai の設定（組織の管理者は Organization settings）→ Capabilities の許可ドメインに、このホスト名を足してください」とホスト名だけを伝え（送り先の URL は書かない）、足してもらえたら `haikan_import` を呼び直して送る。
3. **どちらもできないとき**: 利用者に、渡されている鍵付きのリンクで配管拾いの画面を開き、「ファイル」でこの工事を選んで PDF を落としてもらう。終わったら `haikan_project` で確かめる。

取り込めたら `haikan_project` でシートを確かめ、`haikan-takeoff` の流れに進む。
