"# - **Objeto:** Digitama de Código 🥚
- **Localização:** Centro do Terreno Raso
- **Estado:** Carregando dados...
- **Descrição:** Um ovo feito de luz e linhas de comando verdes. Ele vibra conforme processa as informações do NaturePatamon."

"- ### 🐣 Ciclo de Vida do Digitama
- **Dia 1 ao 12:** Estágio de Dormência (Absorção de dados).
- **Dia 13 ao 14:** Estágio de Atividade (O ovo chacoalha e emite pulsos de energia).
- **Dia 15:** EVENTO DE ECLOSÃO (O código se rompe e o NaturePatamon nasce)."

"- ### ⏳ Status de Incubação
- **Tempo Restante:** 15 Dias
- **Gatilho de Nascimento:** Finalização do carregamento de dados (Data Boot)
- **Regra de Código:** `if days == 15: hatch_digitama()`"
  
"### 🧬 Estágio Baby I: [Nome sugerido: Greymon-Slime ou Datamon-Baby]
- **Aparência:** Uma pequena massa gelatinosa cor de cinza (cor de dado original). Possui olhos fofos e expressivos.
- **Habilidade:** Bolhas de Ar (ou "Bolhas de Pixel") 🫧
- **Efeito:** Ataque padrão de bebês digimon para afastar ameaças.
- **Evolução:** Em 15 dias, os dados cinzas absorvem a energia do terreno e se tornam o NaturePatamon."

- # Dados do Qi-mon
nome = "Qi-mon"
estagio = "Baby I"
cor = "Cinza"

# Regra de Nascimento
dias_para_chocar = 15
if dias_para_chocar == 0:
    print(nome + " nasceu do Digitama!")


