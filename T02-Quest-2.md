#!/bin/bash

# Проверка аргументов командной строки
if [ $# -ne 3 ]; then
    echo "Использование: $0 <путь_до_файла> <строка_для_замены> <замена>"
    exit 1
fi

# Пути и переменные
file_path=$1
search_string=$2
replacement=$3
log_file="src/files.log"
timestamp=$(date +"%Y-%m-%d %H:%M:%S")

# Проверка существования файла
if [ ! -f "$file_path" ]; then
    echo "Файл $file_path не существует."
    exit 1
fi

# Замена строки в файле
sed -i "s/$search_string/$replacement/g" "$file_path"

# Проверка успешности замены
if [ $? -eq 0 ]; then
    echo "[$timestamp] Замена '$search_string' на '$replacement' в файле $file_path выполнена успешно." >> "$log_file"
else
    echo "[$timestamp] Ошибка при замене '$search_string' на '$replacement' в файле $file_path." >> "$log_file"
fi