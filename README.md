# ПМ.06, вариант 15

## Запуск

.NET SDK 10. В корне проекта:

```powershell
dotnet run --urls http://127.0.0.1:5186
```

Открыть в браузере: http://127.0.0.1:5186

## Проверка

В другом окне PowerShell (Python 3):

```powershell
python tests/check.py http://127.0.0.1:5186 tests/cases.json
```
