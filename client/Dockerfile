# Use uma imagem base do Node.js
FROM node:lts-alpine

# Instale o Bun dentro da imagem Node.js
RUN apk add --no-cache curl \
    && curl -fsSL https://bun.sh/install | bash \
    && mv /root/.bun/bin/bun /usr/local/bin/bun \
    && rm -rf /root/.bun

# Define o diretório de trabalho
WORKDIR /app

# Copia os arquivos de dependência
COPY package.json bun.lockb ./

# Instala as dependências com bun
RUN bun install

# Copia o restante do código da aplicação
COPY . .

# Expõe a porta que o Nuxt usará
EXPOSE 3001

# Comando para iniciar a aplicação em modo de desenvolvimento com bun
# A flag --host 0.0.0.0 é necessária para expor o servidor para fora do container
CMD ["bun", "run", "dev", "--host", "0.0.0.0", "--port", "3001"]