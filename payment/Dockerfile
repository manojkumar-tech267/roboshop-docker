FROM python:3.9.25-alpine3.22 as builder
WORKDIR /app
#while running it adds some cache, so we mention no cache
RUN apk add --no-cache build-base linux-headers pcre-dev
COPY requirements.txt .
# inside /install directory all our dependencies will install 
RUN pip3.9 install --prefix=/install -r requirements.txt



FROM python:3.9.25-alpine3.22
EXPOSE 8080
WORKDIR /app
RUN apk add --no-cache pcre
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
#here we are copying dependencies
COPY --from=builder /install /usr/local
COPY --chown=roboshop:roboshop payment.ini *.py requirements.txt /app/
USER roboshop 
CMD ["uwsgi","--ini","payment.ini"]














# FROM python:3.9 as builder    # it may be debian or ubuntu size is more
# EXPOSE 8080
# WORKDIR /app 
# COPY payment.ini .
# COPY *.py .
# COPY requirements.txt .
# RUN pip3 install -r requirements.txt
# ENV CART_HOST=cart \
#     CART_PORT=8080 \
#     USER_HOST=user \
#     USER_PORT=8080 \
#     AMQP_HOST=rabbitmq \
#     AMQP_USER=roboshop \
#     AMQP_PASS=roboshop123 
# CMD ["uwsgi","--ini","payment.ini"]





























































