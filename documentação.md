# 📑 Documentação do Sistema de Estação Meteorológica

## 📌 Índice

1. [Guia de Instalação](#guia-de-instalação)
   - [Sobre o Projeto](#sobre-o-projeto)
   - [Pré-requisitos](#pré-requisitos)
   - [Instalação do Backend](#instalação-do-backend)
     - [Clonar Repositório](#1-clonar-o-repositorio-backend)
     - [Ambiente Virtual](#2-configurar-ambiente-virtual)
     - [Dependências](#3-instalar-dependências)
     - [Banco de Dados](#4-configurar-o-banco-de-dados)
     - [Variáveis de Ambiente](#5-variaveis-de-ambiente)
     - [Execução](#6-rodar-o-backend)
   - [Instalação do Frontend](#instalação-do-frontend)
     - [Clonar Repositório](#1-clonar-o-repositorio-frontend)
     - [Dependências](#2-instalar-dependências-1)
     - [Execução](#3-rodar-o-frontend)
   - [Observações](#observações)

2. [Arquitetura](#arquitetura)
   - [Visão Geral](#visão-geral)
   - [Fluxo de Dados](#fluxo-de-dados)
   - [Diagrama de Arquitetura](#diagrama-de-arquitetura-ascii)
   - [Componentes](#descrição-dos-componentes)
   - [Segurança](#segurança)

3. [Rotas do Backend](#rotas-do-backend)
   - [Endpoints](#2️⃣-endpoints-principais)
     - [Estaçōes Meteorológicas](#21-estaçōes-meteorológicas)
     - [Parâmetros/Sensores](#22-parâmetrossensores)
     - [Medições](#23-medições)
     - [Sistema de Alertas](#24-sistema-de-alertas)
     - [Autenticação](#25-autenticação)
   - [Modelos de Dados](#modelos-completos)
   - [Exemplos Práticos](#5️⃣-exemplos-práticos)

4. [Guia de testes de integração](#Guia-de-testes-de-integração)


---

## Guia de Instalação


---

## 📋 Sobre o Projeto

O projeto é composto por dois módulos principais:

- **Backend:** 
- **Frontend:** 

---

## ✅ Pré-requisitos

Antes de começar, instale:



---

## 🚀 Instalação do Backend

### 1. Clonar o Repositorio Backend

```bash
cd Desktop
git clone https://github.com/TeamHiveAPI/API-2025.02-BACK.git
cd API-2025.02-BACK
```

### 2. Configurar Ambiente Virtual

```bash
python -m venv venv
# Ative o ambiente virtual:
# No Windows:
venv\Scripts\activate
# No Linux/Mac:
source venv/bin/activate
```

### 3. Instalar Dependências



### 4. Configurar o Banco de Dados



### 5. Variaveis de Ambiente



### 6. Rodar o Backend


## 🚀 Instalação do Frontend

### 1. Clonar o Repositorio Frontend



### 2. Instalar Dependências



### 3. Rodar o Frontend



## 🛠️ Observações




## Arquitetura

### arquitetura/arquitetura_sistema.md
# 🏗️ Arquitetura do Sistema 

Este documento descreve a arquitetura do sistema, detalhando os principais componentes, fluxos de dados e integrações.

---

## 📊 Visão Geral


## 🔄 Fluxo de Dados


## 📐 Diagrama de Arquitetura



## 📝 Descrição dos Componentes



## 🔒 Segurança




## 🗂️ Resumo Visual Simplificado




## Rotas do Backend



## 1️⃣ Visão Geral



## 2️⃣ Endpoints Principais



## 3️⃣ Segurança


## 4️⃣ Códigos de Resposta

- **200** - OK (Sucesso)
- **201** - Created (Recurso criado)
- **204** - No Content (Exclusão)
- **400** - Bad Request (Dados inválidos)
- **401** - Unauthorized (Autenticação)
- **404** - Not Found (Recurso não existe)
- **422** - Unprocessable Entity (Validação)
- **500** - Server Error (Erro interno)

---

## 5️⃣ Exemplos Práticos

## 6️⃣ Dashboard




## Guia de testes de integração

### 1. Contexto do Projeto



### 2. Visão da Pirâmide de Testes

        🔺 Testes E2E (Selenium, Playwright)
       🔹 Testes de Integração (pytest, httpx, banco real)
      🔸 Testes Unitários (pytest, Jest)

   

Unitários: garantem lógica isolada.

Integração: garantem comunicação entre módulos.

E2E: garantem fluxos completos do ponto de vista do usuário.

Referência: Martin Fowler - Continuous Delivery & Test Pyramid.

### 3. Objetivos dos Testes de Integração

Validar comunicação Backend ↔ Banco

Validar comunicação Frontend ↔ Backend

Validar consistência de dados reais

Garantir que os módulos interajam corretamente

Bloquear merge caso falhem no pipeline

### 4. Como os Testes de Integração se encaixam no DevOps

Rodam após os testes unitários.

Executados sempre no merge para develop.

Dev Tester supervisiona execução no pipeline.

Corrigir falhas antes de prosseguir para main.

### 5. Práticas de Continuous Delivery

Testes sempre rodando automaticamente no CI.

Feedback rápido para os devs.

Pipeline bloqueia deploy em caso de falha.

Ambientes isolados para execução dos testes.

Minimizar uso de skips (apenas quando controlados).

### 6. Checklists

### Checklist de Execução


### Checklist de Qualidade





### 7. Exemplo de Casos de Teste de Integração
