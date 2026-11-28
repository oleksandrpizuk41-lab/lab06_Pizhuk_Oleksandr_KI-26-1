# Лабораторна робота №6

Програма на C++ для роботи з масивами. Після запуску введіть номер варіанта від 1 до 4. Для третього варіанта також введіть число `k`.

## Код програми

```cpp
#include <algorithm>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <limits>
#include <stdexcept>
#include <vector>

using Array = std::vector<int>;

int readInt(const char* prompt) {
    std::cout << prompt;
    int value;
    if (!(std::cin >> value)) {
        throw std::runtime_error("Expected an integer.");
    }
    return value;
}

Array makeArray(int variant) {
    switch (variant) {
        case 1:
            return {4, 7, 8, 3, 12, 7, 15, -6, 0, 21, 9, 10};
        case 2:
            return {-3, -12, 6, -4, 2, 8, -8, 10, 4, -2, 6, 1, 3, -10};
        case 3:
            return {12, -7, 8, 10, 5, 16, -11, 20, 2, 0, 6, 9};
        case 4:
            return {-8, -12, 6, -4, -2, 8, -8, 10, 4, -2, 6, 1, 3, -10};
        default:
            throw std::runtime_error("Choose a variant from 1 to 4.");
    }
}

template <typename T>
void printArray(const char* label, const std::vector<T>& values) {
    std::cout << label;
    for (const T& value : values) {
        std::cout << ' ' << value;
    }
    std::cout << '\n';
}

void variantOne(const Array& a) {
    std::vector<double> c(a.begin(), a.end());
    int oddCount = 0;

    for (std::size_t i = 0; i < a.size(); ++i) {
        if (a[i] % 2 != 0 && ++oddCount == 2) {
            const int divisor = a[i];
            for (std::size_t j = i; j < a.size(); ++j) {
                c[j] = static_cast<double>(a[j]) / divisor;
            }
            break;
        }
    }

    if (oddCount < 2) {
        std::cout << "Fewer than two odd elements.\n";
    }
    printArray("C =", c);
}

void variantTwo(const Array& a) {
    long long negativeSum = 0;
    long long positiveSum = 0;
    std::size_t negatives = 0;
    std::size_t positives = 0;

    for (const int value : a) {
        if (value < 0) {
            negativeSum += value;
            ++negatives;
        } else if (value > 0) {
            positiveSum += value;
            ++positives;
        }
    }

    std::vector<double> result(a.begin(), a.end());
    if (negatives == a.size()) {
        std::fill(result.begin(), result.end(), 0.0);
    } else if (positives == a.size()) {
        std::fill(result.begin(), result.end(), 1.0);
    } else {
        for (std::size_t i = 0; i < a.size(); ++i) {
            // Index 0 corresponds to position 1.
            if (i % 2 == 0 && positives > 0) {
                result[i] = static_cast<double>(positiveSum) / positives;
            } else if (i % 2 == 1 && a[i] < 0) {
                result[i] = static_cast<double>(negativeSum) / negatives;
            }
        }
    }

    printArray("Result =", result);
}

void variantThree(const Array& a, int k) {
    if (k == 0) {
        std::cout << "Remainders are undefined when k = 0.\n";
        return;
    }
    if (k >= 10) {
        throw std::runtime_error("k must be less than 10.");
    }

    Array c;
    // Store decimal digits in reverse order to avoid product overflow.
    std::vector<int> product{1};
    bool negative = false;

    for (const int value : a) {
        const auto remainder = static_cast<std::int64_t>(value) % k;
        c.push_back(static_cast<int>(remainder));

        if (remainder == 0) {
            continue;
        }

        const auto magnitude = remainder < 0 ? -remainder : remainder;
        negative = negative != (remainder < 0);
        std::int64_t carry = 0;

        for (int& digit : product) {
            const auto partial = digit * magnitude + carry;
            digit = static_cast<int>(partial % 10);
            carry = partial / 10;
        }
        while (carry > 0) {
            product.push_back(static_cast<int>(carry % 10));
            carry /= 10;
        }
    }

    printArray("C =", c);
    std::cout << "Product = ";
    if (negative) {
        std::cout << '-';
    }
    for (auto digit = product.rbegin(); digit != product.rend(); ++digit) {
        std::cout << *digit;
    }
    std::cout << '\n';
}

void variantFour(const Array& b) {
    const int maximum = *std::max_element(b.begin(), b.end());
    int maxNegative = std::numeric_limits<int>::min();
    bool hasNegative = false;

    for (const int value : b) {
        if (value < 0) {
            maxNegative = std::max(maxNegative, value);
            hasNegative = true;
        }
    }

    Array result = b;
    if (hasNegative) {
        for (std::size_t i = 0; i < b.size(); ++i) {
            if (b[i] < 0) {
                result[i] = (i % 2 == 1) ? maximum : maxNegative;
            }
        }
    } else {
        std::cout << "No negative elements.\n";
    }

    printArray("Result =", result);
}

int main() {
    try {
        const int variant = readInt("Variant (1-4): ");
        const Array values = makeArray(variant);
        printArray(variant == 4 ? "B =" : "A =", values);

        switch (variant) {
            case 1:
                variantOne(values);
                break;
            case 2:
                variantTwo(values);
                break;
            case 3:
                variantThree(values, readInt("k (<10): "));
                break;
            case 4:
                variantFour(values);
                break;
        }
    } catch (const std::runtime_error& error) {
        std::cerr << "Error: " << error.what() << '\n';
        return 1;
    }

    return 0;
}
```

## Приклад перевірки

Введіть `3`, натисніть Enter, потім введіть `5` і знову натисніть Enter. Очікуваний результат — `Product = 96`.
