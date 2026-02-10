# SinArray — Сумма синуса за один период

Программа заполняет массив из **10⁷** элементов значениями синуса (один полный период 0→2π) и вычисляет сумму.

## Сборка

### Double (по умолчанию)
```bash
mkdir build && cd build
cmake ..
make
./sin_array
```

### Float
```bash
mkdir build && cd build
cmake -DUSE_FLOAT=ON ..
make
./sin_array
```

## Пересборка (если build уже есть)

**Просто пересобрать:**
```bash
cmake -DUSE_FLOAT=ON ..  # или без флага для double
make
```

**С очисткой:**
```bash
make clean
cmake -DUSE_FLOAT=ON ..
make
```

## 📊 Результаты

**Duble**
Тип массива: double
Количество элементов: 10000000
Сумма элементов: 4.89582e-11

**Float**
Тип массива: float
Количество элементов: 10000000
Сумма элементов: -0.0277862