FROM almalinux:9

RUN dnf -y install postfix cyrus-sasl cyrus-sasl-plain s-nail && \
    dnf clean all

# Postfix 設定ファイル
COPY main.cf /etc/postfix/main.cf

# Gmail 認証情報
COPY sasl_passwd /etc/postfix/sasl_passwd

# DB を生成（ここが重要）
RUN postmap /etc/postfix/sasl_passwd && \
    chmod 600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
