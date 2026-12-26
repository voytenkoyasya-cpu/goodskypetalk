# Імпортуємо бібліотеки для роботи з мережею та потоками
import socket
import threading
import uuid

# Налаштування сервера
HOST = "0.0.0.0"
PORT = 8080

# Максимальний розмір одного повідомлення
MAX_MESSAGE_SIZE = 16 * 1024 * 1024

# Список підключених користувачів
clients = {}

# Захищаємо список клієнтів від одночасної зміни
clients_lock = threading.Lock()


# Надсилаємо повідомлення всім користувачам, крім відправника
def broadcast(data, sender):
    with clients_lock:
        recipients = [
            client for client in clients.values()
            if client != sender
        ]

    for client in recipients:
        try:
            client.sendall(data)
        except OSError:
            disconnect_client(client)


# Обробляємо повідомлення одного клієнта
def handle_client(client):
    buffer = bytearray()

    with clients_lock:
        user_id = next(
            (uid for uid, sock in clients.items()
             if sock == client),
            None
        )

    if user_id is None:
        return

    try:
        while True:
            # Отримуємо частину даних від клієнта
            chunk = client.recv(8192)

            if not chunk:
                break

            buffer.extend(chunk)

            # Повідомлення закінчується символом нового рядка
            while b"\n" in buffer:
                line, _, remainder = buffer.partition(b"\n")
                buffer = bytearray(remainder)

                if not line:
                    continue

                if len(line) > MAX_MESSAGE_SIZE:
                    continue

                # Пересилаємо повідомлення іншим користувачам
                message = b"ID@" + user_id.encode("ascii") + b"@" + line + b"\n"

                broadcast(message, client)

            # Захист від надто великого повідомлення без переносу рядка
            if len(buffer) > MAX_MESSAGE_SIZE:
                break

    except OSError:
        pass

    finally:
        disconnect_client(client)


# Відключаємо користувача
def disconnect_client(client):
    with clients_lock:
        user_id = None

        for uid, sock in clients.items():
            if sock == client:
                user_id = uid
                break

        if user_id is None:
            return

        del clients[user_id]

    try:
        client.close()
    except OSError:
        pass

    print("Користувач відключився:", user_id)


# Запускаємо сервер
def main():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    server.setsockopt(
        socket.SOL_SOCKET,
        socket.SO_REUSEADDR,
        1
    )

    server.bind((HOST, PORT))
    server.listen(10)

    print("Сервер запущено!")

    try:
        while True:
            # Очікуємо нового користувача
            client, address = server.accept()

            user_id = str(uuid.uuid4())

            with clients_lock:
                clients[user_id] = client
                client.sendall(f"ID@{user_id}\n".encode("ascii"))

            print("Підключився:", address, "ID:", user_id)

            # Для кожного користувача створюємо окремий потік
            thread = threading.Thread(
                target=handle_client,
                args=(client,),
                daemon=True
            )

            thread.start()

    except KeyboardInterrupt:
        print("Сервер зупиняється...")

    finally:
        with clients_lock:
            connected_clients = list(clients.values())

        for client in connected_clients:
            disconnect_client(client)

        server.close()


if __name__ == "__main__":
    main()


