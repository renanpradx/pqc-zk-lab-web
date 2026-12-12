# PQC ZK Lab — demonstração interativa

Aplicação web que exemplifica, de forma interativa e executável no
navegador, um laboratório de criptografia pós-quântica e provas de
conhecimento zero.

## O que a aplicação demonstra

- O problema: algoritmo de Shor e o ataque "harvest now, decrypt later",
  com calculadora de exposição
- ML-KEM-768: encapsulamento, adulteração e rejeição implícita
- ML-DSA-65: assinatura e rejeição de mensagem fraudada
- Canal híbrido X25519 + ML-KEM com HKDF-SHA256 e AES-256-GCM reais
  (WebCrypto), com simulação de ataques a cada componente
- Prova ZK de saldo mínimo sem revelar o saldo
- Auditoria: ataque de reentrância passo a passo e correção
- Benchmarks de tamanho clássico × pós-quântico
- Plano de migração pós-quântica em seis passos

Os fluxos PQC/ZK são simulados no navegador com os tamanhos reais dos
padrões NIST; HKDF, AES-GCM e hashes executam de verdade via WebCrypto.
O código criptográfico real (Java, Noir, Solidity) vive no repositório
do laboratório.

## Como rodar

Abra `index.html` em qualquer navegador moderno. Sem build, sem servidor.
