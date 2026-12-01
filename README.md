# Regwright

**Run Stata `.do` files without Stata** — on Linux, macOS, Windows, in CI, and in the browser.

- **Website & browser playground:** https://regwright.com
- **Judged evidence:** https://regwright.com/evidence
- **Command compatibility (501 commands):** https://regwright.com/compatibility
- **Pricing & licences:** https://regwright.com/pricing
- **GitHub Action:** https://github.com/Huckcity/regwright-action
- **Jupyter kernel:** `pip install regwright-kernel`

## Verified benchmarks (`v0.1.0`)

Every number below comes from a full release-build judge run comparing Regwright against Stata 19's published manual output, ReadStat (`pyreadstat`), and published Harvard Dataverse replication logs:

| Benchmark | Result (`v0.1.0`) |
|---|---|
| Stata manual printed examples (token-for-token) | **6,573 / 14,192 (46.3%)** (`[R]` 53.4%, `[D]` 56.6%, `[P]+[U]` 47.6%, `[FN]` 158/168 worked examples) |
| Stata manual silent commands | **5,578 / 11,288** |
| `.dta` dataset parity vs ReadStat | **794 / 794** (779 byte-identical + 15 ReadStat-side truncation/padding differences, 0 mismatches) |
| Harvard Dataverse replication packages | **21 / 267** packages reproduced (≥95% of authors' numbers in order), **143 / 480** runs completed, **31.7%** mean share of authors' numbers matched |
| Implemented commands | **501** (447 registered + 54 language commands) |
| Timeouts | **0** |

## Install

Download the binary for your platform from [Releases](https://github.com/Huckcity/regwright/releases):

- `regwright-linux-x86_64` (static musl)
- `regwright-linux-aarch64` (static musl)
- `regwright-macos-arm64`
- `regwright-macos-x86_64`
- `regwright-windows-x86_64.exe`

```bash
chmod +x regwright-linux-x86_64
mv regwright-linux-x86_64 /usr/local/bin/regwright
regwright --version
regwright -b do analysis.do
```

In GitHub Actions:

```yaml
- uses: Huckcity/regwright-action@v1
  with:
    licence: ${{ secrets.REGWRIGHT_LICENSE }} # omit for Free tier (up to 1,000 obs)
- run: regwright -b do main.do
```

## Licensing

- **Free** (£0): browser playground and CLI on datasets up to 1,000 observations; `.dta` viewer/converter.
- **Pro** (£149/yr), **CI/Server** (£299/yr), **Team** (£599/yr for 5 seats), **Site** (£2,490/yr): unlimited observations, variables, and cores; offline Ed25519 licence keys via https://regwright.com/pricing.

Install a licence key:

```bash
regwright licence install <your-key>
```

## Legal

Regwright is made by **ALGD LTD** (Omagh, Northern Ireland, company number NI744090). Contact: support@regwright.com.
Regwright is an independent clean-room implementation of the Stata language and is not affiliated with or endorsed by StataCorp LLC. "Stata" is a registered trademark of StataCorp LLC.
