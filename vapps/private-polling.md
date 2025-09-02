# vApp Proposal: Private Polling with ZK Proofs

## 👤 Author
- GitHub: @renglut
- Discord: gwelut3

## 📌 Summary
Build a private polling/voting vApp on the Soundness Layer where users can prove their vote is valid without revealing their choice.

## 🎯 Problem Statement
Many online polling systems lack both privacy and verifiability—voters want their voice counted, but not publicly attributed.

## 💡 Solution
Using ZK proofs on Soundness Layer to:
- Confirm that a vote comes from an eligible voter and is within acceptable options.
- Ensure one-time vote per voter without disclosing the actual vote.

## 🚀 Use Case
- Private surveys (e.g. DAO decisions)
- Polling within sensitive communities
- Demonstrations of private verifiable voting systems

## 🔧 Technical Plan
1. Define vote options and voter list.
2. Compile a WASM program to validate and encode votes.
3. Generate proofs via Soundness CLI.
4. Optionally, deploy a frontend demo for voting and proof submission.

## 📅 Milestones
- **Week 1**: Design scheme + data structure.
- **Week 2**: WASM + proof integration.
- **Week 3**: Verifier logic + CLI work.
- **Week 4**: Demo frontend/UI.

## 📚 References
- Soundness Layer documentation
- Ligetron SDK
- ZK voting academic papers
