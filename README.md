# Function 1: Large Power
def large_power(base, exponent):
    return base ** exponent > 5000


# Function 2: Divisible by Ten
def divisible_by_ten(num):
    return num % 10 == 0


# -----------------------------
# Test Cases
# -----------------------------
print("Testing large_power():")
print(large_power(2, 5))     # 32 → False
print(large_power(10, 3))    # 1000 → False
print(large_power(20, 3))    # 8000 → True
print(large_power(5, 5))     # 3125 → False
print(large_power(50, 2))    # 2500 → False
print(large_power(15, 4))    # 50625 → True

print("\nTesting divisible_by_ten():")
print(divisible_by_ten(50))    # True
print(divisible_by_ten(33))    # False
print(divisible_by_ten(100))   # True
print(divisible_by_ten(7))     # False
print(divisible_by_ten(0))     # True
print(divisible_by_ten(1230))  # True
