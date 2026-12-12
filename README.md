# DevOps-FastAPI-TMO31

Практика № 3 по DevOps. Цель: запустить небольшой FastAPI-сервис локально, упаковать его в Docker и проверять сборку в GitHub Actions.

## Маршруты

| Метод и путь | Назначение | Ответ с HTTP 200 |
| --- | --- | --- |
| `GET /` | Приветствие | `{"message":"Hello, FastAPI!"}` |
| `GET /health` | Проверка доступности приложения | `{"status":"ok"}` |

## Файлы

| Файл | Назначение |
| --- | --- |
| `main.py` | Приложение FastAPI и два обработчика запросов |
| `requirements.txt` | Версии FastAPI и Uvicorn |
| `Dockerfile` | Инструкции сборки образа и запуска приложения |
| `.gitignore` | Исключения для Git |
| `.dockerignore` | Исключения из контекста сборки Docker |
| `.github/workflows/ci.yml` | Сборка Docker-образа в GitHub Actions |

## Локальный запуск

Выполни команды из папки проекта в Ubuntu с Python 3.12 и поддержкой `venv`. Если уже создано окружение `~/.venvs/devops-fastapi-tmo31`, можно активировать его.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn main:app
```

Проверка из второго терминала:

```bash
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/health
```

## Запуск через Docker

```bash
docker build -t devops-fastapi-tmo31:local .
docker run --rm -p 127.0.0.1:8080:8000 devops-fastapi-tmo31:local
```

Проверка из второго терминала после запуска Uvicorn:

```bash
curl -i http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/health
```

В обоих вариантах запуска каждый маршрут вернул `200 OK` и JSON из таблицы. Для остановки сервиса нажми `Ctrl+C` в терминале запуска.

## GitHub Actions

Workflow `Docker CI` запускается при push в `main` и при открытии или обновлении pull request в `main`. На машине GitHub с Ubuntu он загружает код и собирает образ командой `docker build -t devops-fastapi-tmo31:ci .`.

Шаг `Build Docker image` успешно завершился в [первом запуске CI](https://github.com/MihaylovvvR1/DevOps-FastAPI-TMO31/actions/runs/48969238395).
