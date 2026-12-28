<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:0098EA,100:7B2FF7&height=250&section=header&text=VerdictGram&fontSize=70&fontColor=ffffff&animation=twinkling&desc=Every%20transaction%20leaves%20a%20trace&descSize=18&descAlignY=72" width="100%" />
</p>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=800&color=00E5FF&center=true&vCenter=true&width=650&lines=%3E+scanning+TON+blockchain...;%3E+tracing+fund+flows...;%3E+clustering+wallets...;%3E+building+the+report+%E2%9C%94" />
</p>
<p align="center">
  <a href="https://t.me/verxbt"><img src="https://img.shields.io/badge/Telegram-@verxbt-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Focus-TON-0098EA?style=for-the-badge&logo=ton&logoColor=white" />
  <img src="https://komarev.com/ghpvc/?username=verdictGRAM&color=7B2FF7&style=for-the-badge&label=VISITORS" />
</p>
<p align="center">
  <a href="#-whoami">About</a> •
  <a href="#-investigation-flow">Flow</a> •
  <a href="#%EF%B8%8F-services">Services</a> •
  <a href="#-threat-map">Threats</a> •
  <a href="#-got-scammed">Got scammed?</a> •
  <a href="#-faq">FAQ</a> •
  <a href="#-contact">Contact</a>
</p>
---
🕵️ whoami
```yaml
alias: VerdictGram
role: Crypto forensics investigator
chain: TON
focus:
  - fund tracing
  - scam analysis
  - wallet clustering
mission: Follow the money
principle: Evidence first, conclusions second
```
> Blockchain remembers everything. My job is to read it.
---
🧭 Investigation flow
```mermaid
flowchart TD
    A[🚨 Incident report] --> B[🔎 Collect addresses and TX hashes]
    B --> C[🧾 Verify the facts]
    C --> D[🕸️ Trace fund flows]
    D --> E{Funds mixed or split?}
    E -- Yes --> F[🧩 Cluster related wallets]
    E -- No --> G[➡️ Follow the direct path]
    F --> H[🏦 Identify exit points]
    G --> H
    H --> I[📄 Report with evidence]
```
Money trail example
```mermaid
flowchart LR
    V[👤 Victim] --> S[🎣 Scam wallet]
    S --> H1[Hop 1]
    S --> H2[Hop 2]
    H1 --> M[Collector]
    H2 --> M
    M --> X[🏦 Exchange deposit]
```
<sub>Illustrative scheme, not a real case.</sub>
---
⚔️ Services
<table align="center">
  <tr>
    <td align="center" width="50%">
      <h3>💸 Fund Tracing</h3>
      Following stolen assets hop by hop
    </td>
    <td align="center" width="50%">
      <h3>🎣 Scam Analysis</h3>
      Breaking down phishing and drainer schemes
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>🕸️ Wallet Clustering</h3>
      Linking related addresses
    </td>
    <td align="center">
      <h3>📑 Reports</h3>
      Clear findings backed by on-chain data
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>🛡️ Due Diligence</h3>
      Checking a wallet or token before a deal
    </td>
    <td align="center">
      <h3>🎓 Awareness</h3>
      Explaining how to avoid common traps
    </td>
  </tr>
</table>
---
🗺 Threat map
Common schemes in the TON and Telegram ecosystem.
<details>
<summary><b>🎣 Phishing via TON Connect</b></summary>
<br>
A fake site asks you to connect a wallet and sign a transaction.
Check the domain character by character
Read what you are signing
Reject anything you did not expect
</details>
<details>
<summary><b>🪙 Fake jettons</b></summary>
<br>
A token copies the name and logo of a popular one.
Compare the jetton master address with an official source
Do not trust the name or icon alone
</details>
<details>
<summary><b>💬 Malicious comments and spam NFTs</b></summary>
<br>
A small transfer or NFT arrives with a link promising a reward.
Do not open the link
Do not sign anything on that site
</details>
<details>
<summary><b>☠️ Address poisoning</b></summary>
<br>
A scammer sends a tiny transfer from a look-alike address.
Never copy an address from transaction history without checking it
Compare the whole address, not only the ends
</details>
<details>
<summary><b>🔑 Seed phrase theft</b></summary>
<br>
Fake support asks for your recovery phrase.
Real support never asks for it
Never type it into a site or a chat
</details>
<details>
<summary><b>🤝 Fake escrow and OTC deals</b></summary>
<br>
A fake guarantor or a clone account joins the deal.
Verify usernames letter by letter
Contact the guarantor through an official channel
</details>
---
🚨 Got scammed?
Act fast and keep the evidence.
[ ] Move remaining funds to a new wallet with a new seed phrase
[ ] Save transaction hashes
[ ] Save the scammer's address
[ ] Take screenshots of chats and websites
[ ] Write down the timeline
[ ] Contact the exchange if funds reached one
[ ] File a police report
[ ] Ignore anyone who promises guaranteed recovery
> ⚠️ I will never ask for your seed phrase or private key.
📋 What to send me
```text
1. Your wallet address:
2. Scammer's address:
3. Transaction hash:
4. Date and time (with timezone):
5. Amount and asset:
6. What happened:
7. Screenshots and links:
```
---
🔬 Methodology
Stage	What happens	Output
01	Intake and fact check	Case summary
02	Data collection	Address list
03	Flow tracing	Transaction graph
04	Clustering	Linked wallets
05	Exit analysis	Services involved
06	Reporting	Evidence report
Confidence levels
Level	Meaning
🟢 High	Directly visible on-chain
🟡 Medium	Several independent indicators
🔴 Low	Hypothesis that needs more data
Principles
Every claim links to a transaction
Facts and assumptions are separated
No accusations without evidence
Client data stays private
---
📑 Report structure
```text
VerdictGram report
├── 1. Summary
├── 2. Incident timeline
├── 3. Involved addresses
├── 4. Fund flow graph
├── 5. Wallet clusters
├── 6. Exit points
├── 7. Confidence assessment
└── 8. Recommended next steps
```
---
🧰 Arsenal
<p align="center">
  <img src="https://img.shields.io/badge/Tonviewer-0098EA?style=flat-square" />
  <img src="https://img.shields.io/badge/Tonscan-0098EA?style=flat-square" />
  <img src="https://img.shields.io/badge/TON_API-0098EA?style=flat-square" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>
---
❓ FAQ
<details>
<summary><b>Can you recover stolen crypto?</b></summary>
<br>
No one can reverse a confirmed transaction. Tracing shows where funds went, which can support an exchange or police request.
</details>
<details>
<summary><b>Can you identify the wallet owner?</b></summary>
<br>
On-chain data alone usually does not reveal a real identity.
</details>
<details>
<summary><b>What do you need to start?</b></summary>
<br>
An address or a transaction hash and a short description.
</details>
<details>
<summary><b>Do you need access to my wallet?</b></summary>
<br>
No. Public addresses are enough.
</details>
---
📡 Contact
<p align="center">
  <a href="https://t.me/verxbt"><img src="https://img.shields.io/badge/Open_a_case-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" /></a>
</p>
<p align="center">
  <sub>Analysis is based on public on-chain data and is not legal advice.</sub>
</p>
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B2FF7,100:0098EA&height=120&section=footer" width="100%" />
</p>
