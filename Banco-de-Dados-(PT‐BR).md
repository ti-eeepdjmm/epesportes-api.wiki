## **Banco Relacional (PostgreSQL - Supabase)**
### **Tabelas principais:**

1. **usuarios** (Usuários)
   - `id` (PK)
   - `nome`
   - `email` (único)
   - `senha` (hash)
   - `foto_perfil`
   - `time_favorito_id` (FK → times, opcional)
   - `eh_atleta` (boolean) *(true = atleta, false = usuário comum)*
   - `data_nascimento` (DATE, opcional)
   - `criado_em`

2. **times** (Times)
   - `id` (PK)
   - `nome`
   - `logo`
   - `criado_em`

3. **jogadores** (Jogadores)
   - `id` (PK)
   - `usuario_id` (FK → usuarios, opcional) *(se vinculado a um usuário)*
   - `time_id` (FK → times)
   - `posicao`
   - `numero_camisa`

4. **escalacao** (Escalação do Time)
   - `id` (PK)
   - `time_id` (FK → times)
   - `partida_id` (FK → partidas)
   - `jogador_id` (FK → jogadores)
   - `titular` (boolean) *(true = titular, false = reserva)*

5. **jogos** (Jogos)
   - `id` (PK)
   - `nome`
   - `descricao`
   - `regras`
   - `criado_em`

6. **partidas** (Partidas)
   - `id` (PK)
   - `jogo_id` (FK → jogos)
   - `time1_id` (FK → times)
   - `time2_id` (FK → times)
   - `placar_time1`
   - `placar_time2`
   - `status` (agendada, em andamento, finalizada)
   - `data_partida`

7. **estatisticas_partida** (Estatísticas das Partidas por Time)
   - `id` (PK)
   - `partida_id` (FK → partidas)
   - `time_id` (FK → times)
   - `gols`
   - `jogadores_gols` (JSONB) *(lista de jogadores que marcaram e a quantidade de gols)*
   - `faltas`
   - `chutes`
   - `penaltis`
   - `posse_bola`

8. **ranking_jogadores** (Ranking de Jogadores)
   - `id` (PK)
   - `jogador_id` (FK → jogadores)
   - `gols`
   - `assistencias`
   - `cartoes_amarelos`
   - `cartoes_vermelhos`

9. **classificacao_times** (Classificação dos Times)
   - `id` (PK)
   - `time_id` (FK → times)
   - `pontos`
   - `vitorias`
   - `empates`
   - `derrotas`
   - `gols_marcados`
   - `gols_sofridos`
   - `saldo_gols`

10. **mencoes** (Menções em Postagens e Comentários)
   - `id` (PK)
   - `postagem_id` (FK → resenha_posts, opcional)
   - `comentario_id` (FK → resenha_posts.comentarios, opcional)
   - `usuario_mencionado_id` (FK → usuarios)
   - `jogador_mencionado_id` (FK → jogadores, opcional)
   - `data_mencao`

11. **estatisticas_engajamento** (Estatísticas de Engajamento)
   - `id` (PK)
   - `usuario_id` (FK → usuarios)
   - `postagens_criadas`
   - `comentarios_feitos`
   - `curtidas_recebidas`
   - `videos_visualizados`
   - `atualizado_em`

12. **preferencias_usuario** (Preferências do Usuário)
   - `id` (PK)
   - `usuario_id` (FK → usuarios)
   - `modo_escuro` (boolean)
   - `notificacoes_ativas` (boolean)

---

## **Banco NoSQL (MongoDB)**
### **Coleções principais:**

1. **resenha_posts** (Postagens da Resenha)
   ```json
   {
     "id": "uuid",
     "usuario_id": "id do usuário",
     "conteudo": "Texto do post",
     "midia": ["URL da imagem ou vídeo"],
     "reacoes": {
       "gostei": ["id_usuario1", "id_usuario2"],
       "monstro": ["id_usuario3"],
       "joga_muito": ["id_usuario4"],
       "golaço": ["id_usuario5"],
       "tirou_onda": ["id_usuario6"]
     },
     "comentarios": [
       {
         "usuario_id": "id do usuário",
         "conteudo": "Comentário",
         "data_comentario": "timestamp"
       }
     ],
     "data_postagem": "timestamp"
   }
   ```

2. **enquetes** (Enquetes)
   ```json
   {
     "id": "uuid",
     "usuario_id": "id do usuário que criou",
     "pergunta": "Qual time vai ganhar?",
     "opcoes": [
       {"opcao": "Time A", "votos": 10},
       {"opcao": "Time B", "votos": 5}
     ],
     "encerramento": "timestamp"
   }
   ```

3. **notificacoes** (Notificações)
   ```json
   {
     "id": "uuid",
     "usuario_id": "id do usuário",
     "tipo": "curtida, comentário, novo jogo",
     "referencia": "id da postagem/jogo",
     "data": "timestamp",
     "lida": false
   }
   ```

4. **atividade_usuarios** (Atividade dos Usuários)
   ```json
   {
     "id": "uuid",
     "usuario_id": "id do usuário",
     "tipo_atividade": "postagem, comentário, reação",
     "referencia": "id da postagem/comentário",
     "data_atividade": "timestamp"
   }
   ```

---

O banco suporta:
- **Escalação de jogadores para partidas específicas**
- **Usuários definindo um time favorito**
- **Opção para usuários se cadastrarem como atletas**
- **Armazenamento da data de nascimento dos usuários**
- **Integração entre estatísticas e escalação de partidas**
- **Armazenamento de estatísticas gerais de cada time na partida**
- **Ranking de jogadores com gols, assistências e cartões**
- **Classificação de times armazenando desempenho**
- **Métricas de engajamento da Resenha, incluindo menções, usuários mais ativos e reações personalizadas**