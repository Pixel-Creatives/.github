<div align="center">

<!-- Substitui o link abaixo por um banner real da Pixel Creatives quando tiveres -->
<h1>⚡ AI Booking Agent — Starter Kit</h1>

<p><strong>Agente de Inteligência Artificial em TypeScript para atendimento ao cliente e marcação automática de reservas.</strong></p>

<p>
  <a href="https://pixelcreatives.pt"><img src="https://img.shields.io/badge/Made_by-Pixel_Creatives-000000?style=for-the-badge" alt="Pixel Creatives" /></a>
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/AI-Function_Calling-8A2BE2?style=for-the-badge" alt="AI Function Calling" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="License MIT" />
</p>

<p>
  <a href="#-como-funciona">Como Funciona</a> •
  <a href="#-arquitetura">Arquitetura</a> •
  <a href="#-início-rápido">Início Rápido</a> •
  <a href="#-exemplo-de-código">Código</a> •
  <a href="#-sobre-a-pixel-creatives">Pixel Creatives</a>
</p>

</div>

---

## 🎯 O Problema vs. A Solução

| Sem Automação | Com o AI Booking Agent |
| :--- | :--- |
| Respostas lentas fora do horário comercial | Atendimento instantâneo **24/7** |
| Mensagens perdidas no WhatsApp / Instagram | Captação e qualificação **automática** de leads |
| Registo manual de reservas e erros humanos | **Function Calling** estruturado direto para o sistema |

---

## 🔄 Como Funciona

Do primeiro *"Olá"* à reserva confirmada — sem templates rígidos, com o tom de voz real da marca:

```text
[ Cliente ] ──► WhatsApp / Web / Instagram
     │
     ▼
[ AI Agent (agent.ts) ] ──► Interpreta intenção + consulta regras do negócio
     │
     ├──► Responder FAQ (horários, preços, localização)
     └──► Executar Ação (criar_reserva / agendar_reunião / notificar_equipa)
     │
     ▼
[ Sistema / CRM ] ──► Reserva registada + Confirmação enviada ao cliente
