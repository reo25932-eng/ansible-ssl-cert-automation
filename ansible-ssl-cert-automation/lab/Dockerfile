FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    nginx \
    openssh-server \
    python3 \
    openssl \
    && rm -rf /var/lib/apt/lists/*

# SSHログイン設定（ローカル検証用）
RUN mkdir -p /var/run/sshd \
    && echo 'root:ansible_lab_pass' | chpasswd \
    && sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config \
    && sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# 初期の自己署名証明書を配置
RUN mkdir -p /etc/ssl/certs /etc/ssl/private \
    && openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
       -keyout /etc/ssl/private/server.key \
       -out /etc/ssl/certs/server.crt \
       -subj "/CN=initial.example.local" \
    && chmod 644 /etc/ssl/certs/server.crt \
    && chmod 600 /etc/ssl/private/server.key

# Nginx HTTPS設定
RUN printf 'server {\n\
    listen 443 ssl;\n\
    server_name _;\n\
    ssl_certificate /etc/ssl/certs/server.crt;\n\
    ssl_certificate_key /etc/ssl/private/server.key;\n\
    location / {\n\
        return 200 "SSL OK\\n";\n\
        add_header Content-Type text/plain;\n\
    }\n\
}\n' > /etc/nginx/sites-available/default

EXPOSE 22 443

CMD ["sh", "-c", "nginx && /usr/sbin/sshd -D"]