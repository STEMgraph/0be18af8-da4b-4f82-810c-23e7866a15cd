<!---
{
  "id": "0be18af8-da4b-4f82-810c-23e7866a15cd",
  "depends_on": [
    "b84109dc-c1a3-4acd-90b0-60758873854c",
    "76bd92a3-ba4d-4048-aa73-a0be33492c58"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2025-12-18",
  "keywords": ["C++", "JSON", "nlohmann", "CMake", "FetchContent", "structured data"],
  "license":"
Copyright 2025 Stephan Bökelmann

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

}"
--->

# Using `nlohmann::json` with CMake and FetchContent

> In this exercise you will learn how to use the popular C++ JSON library `nlohmann::json` to parse, create, and manipulate JSON data. Furthermore we will explore how to install and link this header-only library using CMake's `FetchContent` mechanism.

## Introduction

The `nlohmann::json` library is a header-only C++11 library that offers an intuitive syntax for working with JSON data. It maps JSON types directly to familiar C++ STL types:

- JSON **objects** map to `std::map<std::string, ...>` or `nlohmann::json::object_t`
- JSON **arrays** map to `std::vector`
- JSON **strings** map to `std::string`
- JSON **numbers** map to `int`, `double`, etc.
- JSON **booleans** and **null** are directly supported

This library uses modern C++ features like initializer lists and operator overloading to make manipulating JSON documents concise and readable.

In this exercise, you'll write a small program that constructs a JSON object in memory, writes it to a file, and reads it back. You will use CMake `FetchContent` to fetch the library without installing it globally.

### Further Readings and Other Sources

- GitHub: [nlohmann/json](https://github.com/nlohmann/json)
- Documentation: [https://json.nlohmann.me](https://json.nlohmann.me)
- Video: “JSON for Modern C++” by Niels Lohmann, CppCon

---

## Tasks

---

### Task 1: Setup Your Project and Fetch the Library

Create the project structure:

```

json_demo/
├── CMakeLists.txt
└── src/
└── main.cpp

````

Write the root `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(JSONDemo)

include(FetchContent)

FetchContent_Declare(
  json
  GIT_REPOSITORY https://github.com/nlohmann/json.git
  GIT_TAG v3.12.0
)

FetchContent_MakeAvailable(json)

add_executable(json_demo src/main.cpp)
target_link_libraries(json_demo PRIVATE nlohmann_json::nlohmann_json)
````

---

### Task 2: Write a C++ Program Using `nlohmann::json`

In `src/main.cpp`:

```cpp
#include <iostream>
#include <fstream>
#include <nlohmann/json.hpp>

int main() {
    using json = nlohmann::json;

    // Create a JSON object
    json profile = {
        {"name", "Ada Lovelace"},
        {"born", 1815},
        {"skills", {"mathematics", "programming", "poetry"}},
        {"is_active", false},
        {"meta", {
            {"verified", true},
            {"score", 99.5},
            {"tags", nullptr}
        }}
    };

    // Print to terminal
    std::cout << profile.dump(4) << "\n";

    // Write to file
    std::ofstream out("profile.json");
    out << profile.dump(4);
    out.close();

    // Read back from file
    std::ifstream in("profile.json");
    json loaded;
    in >> loaded;

    // Access fields
    std::cout << "Name: " << loaded["name"] << "\n";
    std::cout << "Skill #2: " << loaded["skills"][1] << "\n";
    std::cout << "Verified: " << std::boolalpha << loaded["meta"]["verified"] << "\n";

    return 0;
}
```

---

### Task 3: Build and Run

```bash
cmake -B build
cmake --build build
./build/json_demo
```

You should see the formatted JSON on the console and a file `profile.json` created in your directory.

---

## Questions

**1. How does `nlohmann::json` represent null in C++?**

<details>
<summary>Click to reveal answer</summary>

It uses `nullptr` to assign a null value inside a JSON object.

</details>

**2. What does the `dump(4)` method do?**

<details>
<summary>Click to reveal answer</summary>

It serializes the JSON object to a string with an indentation of 4 spaces for pretty-printing.

</details>

**3. How are arrays created in `nlohmann::json`?**

<details>
<summary>Click to reveal answer</summary>

Using initializer lists or assigning a `std::vector` to a key — e.g., `{"skills", {"a", "b"}}`.

</details>

**4. Can you access nested fields using chained keys?**

<details>
<summary>Click to reveal answer</summary>

Yes, e.g. `json["meta"]["verified"]` accesses a nested boolean inside the `meta` object.

</details>

**5. What happens if you access a missing field?**

<details>
<summary>Click to reveal answer</summary>

It throws an exception (e.g., `out_of_range`) unless you check with `.contains()` first.

</details>

---

## Advice

The `nlohmann::json` library allows you to interact with JSON data in a natural and idiomatic C++ way. It is safe, expressive, and easy to integrate using CMake FetchContent. You’ll find it useful when interacting with REST APIs, configuration files, or any data format requiring serialization. Always validate your data structure before accessing fields. Use `contains()` or exception handling to guard against missing or malformed inputs.

For further practice, try extending the JSON with additional data types or writing a function that modifies and returns a JSON object.

---
