# Привет, я cxxflower 👋

Разрабатываю инструменты и серверные модули — в основном вокруг Garry's Mod, Rust и инфраструктуры.

## Проекты

### [gmsv_libgit2_gmod](https://github.com/cxxflower/gmsv_libgit2_gmod)
Бинарный модуль Garry's Mod (`gmsv`) для работы с Git из Lua через libgit2.

- Rust + gmod-rs + git2-rs (vendored libgit2/OpenSSL)
- Асинхронные задачи (`Task`) для тяжёлых операций (clone/fetch/push/pull и т.д.)
- Практичный Lua API для репозиториев, коммитов, веток, diff, merge и remote-операций

### [gmsv_postgres_gmod](https://github.com/cxxflower/gmsv_postgres_gmod)
Бинарный модуль Garry's Mod (`gmsv`) для PostgreSQL на Rust.

- Асинхронный API (Task/callback), без блокировки серверного потока
- Подключение с TLS/mTLS, пул соединений, query/exec/prepare/transactions
- LISTEN/NOTIFY, COPY, курсоры, typed params, JSON/quote helpers
- Подробная документация с примерами

## Стек

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=nodejs,js,lua,html,css,postgres,php,python,rust,linux&perline=10" alt="Node.js, JavaScript, Lua, HTML, CSS, PostgreSQL, PHP, Python, Rust, Linux" />
  </a>
</p>
