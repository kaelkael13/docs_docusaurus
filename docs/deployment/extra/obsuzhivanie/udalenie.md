# Удаление

## Bpium

<Tabs>
<TabItem value="windows" label="windows">
1. Запустите `bpium-server-uninstall-service.bat`, он остановит и удалит службу
2. Удалите файлы сервера Bpium
</TabItem>

<TabItem value="linux" label="linux">
1. Остановите демон`supervisorctl stop bpium`
2. Удалите его конфиг`rm /etc/supervizor/conf.d/bpium.conf`
3.  Перезапустите supervisor:

    ```
    supervisorctl reread
    supervisorctl update
    ```
4. Удалите файлы сервера Bpium
</TabItem>
</Tabs>

## Bpium S3

<Tabs>
<TabItem value="windows" label="windows">
1. Запустите`bpium-s3-uninstall-service.bat`,он остановит и удалит службу
2. Удалите файлы сервера Bpium
</TabItem>

<TabItem value="linux" label="linux">
1. Остановите демон`supervisorctl stop bpium-s3`
2. Удалите его конфиг`rm /etc/supervizor/conf.d/bpium-s3.conf`
3.  Перезапустите supervisor:

    ```
    supervisorctl reread
    supervisorctl update
    ```
4. Удалите файлы сервера Bpium S3
</TabItem>
</Tabs>

## Bpium BPM

<Tabs>
<TabItem value="windows" label="windows">
1. Запустите`bpium-bpm-uninstall-service.bat`, он остановит и удалит службу
2. Удалите файлы сервера Bpium
</TabItem>

<TabItem value="linux" label="linux">


1. Остановите демон`supervisorctl stop bpium-bpm`
2. Удалите его конфиг`rm /etc/supervizor/conf.d/bpium-bpm.conf`
3.  Перезапустите supervisor:

    ```
    supervisorctl reread
    supervisorctl update
    ```
4. Удалите файлы сервера Bpium BPM
</TabItem>
</Tabs>
