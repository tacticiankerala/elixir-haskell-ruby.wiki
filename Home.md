Welcome to the elixir-haskell-ruby wiki!

## Python

    def pick(n):
        return int(n % 3 == 0) + 2 * int(n % 5 == 0)

    for n in range(1, 100):
        print [str(n), "FIZZ", "BUZZ", "FIZZBUZZ"][pick(n)]

## Haskell
    pick x y = if length x == 0 then y else x

    fizz = cycle ["", "", "FIZZ"]
    buzz = cycle ["", "", "", "", "BUZZ"]
    forb = zipWith (++) fizz buzz
    nums = map show [1..]
    fizzbuzz = zipWith(pick) forb nums 