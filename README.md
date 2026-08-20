# Rust Refactoring Project

Рефакторинг кода

## Запуск

```bash
cargo test -- --nocapture
cargo test test_all -- --nocapture
cargo run example.log
```

## Исправления

- лишние вызовов `clone()`;
- ненужные обертки `Rc<RefCell<T>>` и тд;
- итераторы вместо циклов;
- лишние `unsafe`;
- ненужный `singleton`;
- лишня валидация вместо `tight`-типов;
- дженерики для функций;
- дженериками вместо трей объектов;
- `match` вместо `if`;
- `enum` Box-ing;
- макросы вместо увеличения элементов в кортеже;
- обработка ошибок.
