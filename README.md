# hanx-oracle-stamps

ある非公開の記録について、「いつからあったか」「後から直していないか」「記録の列が 1 本だけか」を、第三者が後から確かめられるようにするための場所です。

ここにあるのは、記録の目録の**封**(ハッシュの鎖)と、その**時刻の証明**だけです。記録の中身・ファイルの名前・件数は含みません。記録そのものは非公開です。

## 置いてあるもの

- `chain.jsonl`:1 行が 1 つの封です。
  - `seq`:0 からの通し番号
  - `at`:封を作った時刻(UTC)
  - `prev`:前の行の SHA-256(最初の行は `null`)
  - `root`:そのとき増えた記録ファイルの項目から作った、ハッシュの木の根(RFC 6962 の Merkle Tree Hash、SHA-256)
  - `v`:形の版
  - **行(改行を除く)の SHA-256 が、その封の SHA-256** です。次の行の `prev` と、証明ファイルの名前に入っています。
- `proofs/YYYY-MM/<seq>-<SHA-256>.freetsa.tsr`:RFC 3161 のタイムスタンプ(FreeTSA)。封の SHA-256 に付いています。
- `proofs/YYYY-MM/<seq>-<SHA-256>.sigstore.tsr`:同じく RFC 3161 のタイムスタンプ(Sigstore の公開のタイムスタンプ局。2026-12 から)。同じ封の SHA-256 に付いています。
  - タイムスタンプ局は 2 つで、どちらにも毎回頼みます。片方の局の証明が付かなかった回は、その局のファイルがありません(どちらも無い封は、後の封の証明が鎖で覆います)。同じ封に、後の回で付け直した証明(後の時刻)が足されることがあります。
- `proofs/YYYY-MM/<seq>-<SHA-256>.ots`:OpenTimestamps の証明(ビットコインに刻まれる前)。
- `proofs/YYYY-MM/<seq>-<SHA-256>.complete.ots`:同じ証明の、ビットコインに刻まれたあとの版。

行と証明ファイルは足すだけで、置いたものは変えません。

## 確かめ方

1. 封の SHA-256(`<n>` は `seq` + 1):

   ```bash
   sed -n '<n>p' chain.jsonl | tr -d '\n' | shasum -a 256
   ```

   次の行の `prev` と、証明ファイルの名前の値と同じになります。

2. その SHA-256 に、いつ証明が付いたか(FreeTSA。ルート証明書は https://freetsa.org/files/cacert.pem ):

   ```bash
   openssl ts -verify -digest <SHA-256> -in proofs/<…>.freetsa.tsr -CAfile cacert.pem
   openssl ts -reply -in proofs/<…>.freetsa.tsr -text
   ```

   Sigstore の局の証明も同じ形です。ルート証明書は https://timestamp.sigstore.dev/api/v1/timestamp/certchain の 2 枚目(`CN=sigstore-tsa-selfsigned`)で、Sigstore の `trusted_root.json` にも同じ物が入っています。
   指紋(SHA-256)は `2aca8fea5d3ce48b01cc77076293c280e6c23ffe44034757ee7833ca9f45d633` です。2 枚目だけを `sigstore_root.pem` に保存して使います。
   **OpenSSL を使ってください**(4.1.0 で確かめました)。macOS に最初から入っている `openssl`(LibreSSL)では、Sigstore の証明は正しくても `Verification: FAILED` になります(署名の証明書の示し方が RFC 5816 の形で、LibreSSL が読めないため)。

   ```bash
   openssl x509 -in sigstore_root.pem -outform DER | shasum -a 256
   openssl ts -verify -digest <SHA-256> -in proofs/<…>.sigstore.tsr -CAfile sigstore_root.pem
   openssl ts -reply -in proofs/<…>.sigstore.tsr -text
   ```

3. 同じく、ビットコインのブロックで(OpenTimestamps の公式クライアント。自分のビットコインのノードが要ります):

   ```bash
   ots verify -d <SHA-256> proofs/<…>.complete.ots
   ```

   ノードが無い場合は `ots --no-bitcoin verify -d <SHA-256> proofs/<…>.complete.ots` が出すブロックの番号と merkle root を、ブロックエクスプローラーで見比べます。

将来、記録の一部を見せるときは、その部分がここの封に含まれていたことを、ハッシュの経路(見せる行 → ファイルの項目 → `root`)で示します。

---

This repository holds only a hash chain ("seals") of a private record and timestamp proofs for each seal (RFC 3161 by FreeTSA and, since December 2026, also by the Sigstore public timestamp authority — `*.freetsa.tsr` / `*.sigstore.tsr`; and OpenTimestamps on Bitcoin). Both RFC 3161 authorities are asked every time, so a seal may have a proof from only one of them when the other failed. Verify `*.sigstore.tsr` with OpenSSL (checked with 4.1.0), not with the LibreSSL `openssl` shipped with macOS, which rejects the RFC 5816 signing-certificate attribute and reports `Verification: FAILED` for a valid proof. It contains no record content, file names, or counts. Each line of `chain.jsonl` is one seal; the SHA-256 of the line (without the trailing newline) is the value the proofs attest to, and is the `prev` of the next line. Lines and proof files are append-only.
