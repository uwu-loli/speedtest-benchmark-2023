# speedtest-benchmark-2023

> Бенчмарк SSH/SCP upload скорости с оптимизацией размера буфера для максимальной пропускной способности

[![Rust](https://img.shields.io/badge/rust-1.75+-orange.svg)](https://www.rust-lang.org)
[![SSH2](https://img.shields.io/badge/ssh2-0.9-blue.svg)](https://docs.rs/ssh2)
[![Performance](https://img.shields.io/badge/performance-70--90_Mbit/s-green.svg)]()

## 📋 О проекте

**speedtest** — это бенчмарк для измерения скорости загрузки файлов через SSH/SCP с различными размерами буферов. Проект показывает как достичь 70-90 Мbit/s через оптимизацию буферизации, превосходя аналогичные реализации на C# (40 Mbit/s) и C++ (50-80 Mbit/s).

### Основные возможности

- 🚀 **Высокая скорость** — 70-90 Mbit/s на гигабитном канале
- 📊 **Оптимизированная буферизация** — 654000 байт на чтение
- ⏱️ **Замеры времени** — через `chrono::Utc::now().timestamp()`
- 🔐 **SSH2 интеграция** — работа через libssh2

## 🛠 Архитектура

### Технологический стек

```
┌───────────────────────────────────────┐
│    speedtest-benchmark-2023           │
├───────────────────────────────────────┤
│ • ssh2 0.9.4 — SSH/SFTP/SCP          │
│ • chrono 0.4.26 — время              │
│ • TcpStream — сетевое соединение     │
└───────────────────────────────────────┘
```

### Алгоритм работы

```
1. TcpStream::connect("server:port")
          ↓
2. SSH2 handshake + password auth
          ↓
3. SFTP mkdir + SCP send session
          ↓
4. Чтение локального файла блоками 654000 байт
          ↓
5. Запись в remote_file через scp_send
          ↓
6. Замер времени на каждом этапе
```

## 🚀 Использование

### Настройка

Отредактируйте параметры подключения в `main.rs`:

```rust
let tcp = TcpStream::connect("185.43.6.251:66")?;
sess.userauth_password("root", "your_password")?;

let local_file = "C:\\Users\\User\\Downloads\\1000MB.test";
let remote_path = "/root/direxample/file1.speed";
```

### Запуск

```bash
cargo run --release

# Вывод:
# 1: 0          # Время подключения
# 2: 5          # Время подготовки
# 3: 115        # Время загрузки (секунды)
```

## 💡 Как это работает

### Основной код

```rust
fn main() {
    let start = chrono::Utc::now().timestamp();

    // 1. Подключение
    let tcp = TcpStream::connect("185.43.6.251:66").unwrap();
    let mut sess = Session::new().unwrap();
    sess.set_tcp_stream(tcp);
    sess.handshake().unwrap();
    sess.userauth_password("root", "").unwrap();

    let sftp = sess.sftp().unwrap();
    println!("1: {}", chrono::Utc::now().timestamp() - start);

    // 2. Открытие файлов
    let mut file = LocalFile::open("C:\\Users\\User\\Downloads\\1000MB.test").unwrap();
    let need_bytes = file.metadata().unwrap().len();

    sftp.mkdir(Path::new("/root/direxample"), 0o777).ok();
    let mut remote_file = sess.scp_send(
        Path::new("/root/direxample/file1.speed"),
        0o644,
        need_bytes,
        None
    ).unwrap();

    println!("2: {}", chrono::Utc::now().timestamp() - start);

    // 3. Передача данных
    let mut uploaded_bytes: usize = 0;
    let need_bytes_usize = need_bytes as usize;

    while need_bytes_usize > uploaded_bytes {
        let mut buffer: [u8; 654000] = [0; 654000];

        match file.read(&mut buffer) {
            Ok(bytes_read) if bytes_read != 0 => {
                let mut up_bytes = 0;

                // Запись всего блока
                while up_bytes < bytes_read {
                    let bytes_count = remote_file.write(&buffer[up_bytes..bytes_read]).unwrap();
                    up_bytes += bytes_count;
                }

                uploaded_bytes += up_bytes;
            }
            Err(err) => {
                println!("Err2: {}", err);
                break;
            }
            _ => {}
        }
    }

    // 4. Завершение
    remote_file.send_eof().unwrap();
    remote_file.wait_eof().unwrap();
    remote_file.close().unwrap();
    remote_file.wait_close().unwrap();

    println!("3: {}", chrono::Utc::now().timestamp() - start);
}
```

### Оптимизация размера буфера

```rust
// Эволюция размера буфера:
const BUFFER_V1: usize = 32700;   // SCP stack limit
const BUFFER_V2: usize = 654000;  // ✅ Оптимально!
const BUFFER_V3: usize = 655360;  // Максимум (может быть нестабильно)

// Почему 654000?
// - Кратно 1024 (641 КБ)
// - Близко к max, но с запасом безопасности
// - Оптимально для TCP window scaling
```

## 📊 Результаты бенчмарков

### Тест 1: Файл 60 МБ

| Язык | Время | Средняя скорость |
|------|-------|------------------|
| **Rust** | 10 сек | **48 Mbit/s** |
| C# | 13 сек | 37 Mbit/s |
| C++ | 9 сек | 53 Mbit/s |

### Тест 2: Файл 1 ГБ (текущая версия, buffer=654000)

| Язык | Время | Средняя скорость |
|------|-------|------------------|
| **Rust** | 110 сек | **70-90 Mbit/s** |
| C# | 214 сек | 40 Mbit/s |
| C++ | 123 сек | 50-80 Mbit/s |

### Тест 3: Файл 1 ГБ (старая версия, меньший buffer)

| Язык | Время | Средняя скорость |
|------|-------|------------------|
| Rust | 164 сек | 50 Mbit/s |
| C# | 193 сек | 40 Mbit/s |
| C++ | 164 сек | 50-60 Mbit/s |

**Вывод:** Rust с оптимальным буфером быстрее на **47%** чем C# и на **11%** чем C++!

## 🔬 Технические детали

### SSH2 сессия

```rust
// Handshake
sess.set_tcp_stream(tcp);
sess.handshake()?;

// Аутентификация
sess.userauth_password("user", "pass")?;

// Проверка успешности
assert!(sess.authenticated());
```

### SFTP vs SCP

```rust
// SFTP (медленнее, но удобнее)
let sftp = sess.sftp()?;
sftp.mkdir(path, 0o777)?;

// SCP (быстрее для больших файлов)
let remote_file = sess.scp_send(path, 0o644, size, None)?;
```

### Обработка частичной записи

```rust
// ВАЖНО: write() может записать меньше, чем запрошено!
let mut up_bytes = 0;
while up_bytes < bytes_read {
    let written = remote_file.write(&buffer[up_bytes..bytes_read])?;
    up_bytes += written;  // Накопление записанных байтов
}
```

## 📁 Структура проекта

```
speedtest-benchmark-2023/
├── src/
│   ├── main.rs           # Текущая оптимизированная версия
│   ├── main_old.rs       # Старая версия (buffer=32700)
│   ├── main_classic.rs   # Классическая реализация
│   ├── main_vec_stack.rs # Версия с Vec вместо массива
│   ├── main_stack.rs     # Stack-only версия
│   ├── main_scp.rs       # Только SCP без SFTP
│   ├── main_ram_bb.rs    # RAM benchmarks
│   ├── not_work.rs       # Нерабочие эксперименты
│   └── not_work_number10.rs
├── dirs, dirs2           # Тестовые данные
├── README.txt            # Оригинальные заметки
└── Cargo.toml
```

## ⚠️ Важные замечания

### Безопасность

- **Hardcoded credentials** — не коммитьте пароли!
- **No host key verification** — уязвимо к MITM
- **Plain text auth** — используйте SSH keys

### Ограничения

- **Только password auth** — нет поддержки ключей
- **Один файл** — нет batch upload
- **Нет обработки ошибок** — unwrap() везде
- **Blocking I/O** — нет async

## 📚 Применение

- **Benchmarking** — сравнение производительности языков
- **Backup systems** — загрузка бэкапов на сервер
- **Log shipping** — отправка логов через SSH
- **File sync** — синхронизация больших файлов

## 🧰 Зависимости

| Крейт | Версия | Назначение |
|-------|--------|------------|
| `ssh2` | 0.9.4 | SSH/SFTP/SCP протокол |
| `chrono` | 0.4.26 | Измерение времени |

## 🔧 Возможные улучшения

- [ ] SSH key authentication
- [ ] Async I/O через `tokio`
- [ ] Прогресс-бар через `indicatif`
- [ ] Retry logic при обрывах
- [ ] Batch upload нескольких файлов
- [ ] Compression (zlib) для текстовых файлов

## 🤝 Автор

**uwu-loli**
GitHub: [@uwu-loli](https://github.com/uwu-loli)

## 📄 Лицензия

MIT License

## ⚠️ Disclaimer

Образовательный проект 2023 года для бенчмарка SSH file transfer. Содержит тестовые credentials — не использовать в продакшне!

---

**Сделано с 🦀 для оптимизации SSH передачи файлов**
