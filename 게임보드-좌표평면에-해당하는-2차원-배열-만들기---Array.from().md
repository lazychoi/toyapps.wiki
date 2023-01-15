```javascript
class Board {

    // Reset the Board when starting a new game
    reset() {
        this.grid = this.getEmptyBoard();
    }

    getEmptyBoard() {
        return Array.from (
            {length: ROWS}, () => Array(COLS).fill(0)
        );
    }
}

let board = new Board();
board.reset();
console.table(board.getEmptyBoard());
```
![image](https://user-images.githubusercontent.com/8787919/212528337-30992a94-f1bd-43e2-b37b-4ce38fedc996.png)

Array.from ( arrayLike )

```javascript
Array.from({length:5}); // 크기 5의 빈 배열 반환

// 0: undefined
// 1: undefined
// 2: undefined
// 3: undefined
// 4: undefined
// length: 5
```

Array.from ( arrayLike, mappingFunction )
연속된 숫자로 이루어진 배열 만들기

```javascript
Array.from({length:5}, () => 1); // 크기 5의 배열의 모든 요소를 1로 설정

// (5) [1, 1, 1, 1, 1]

// Since the array is initialized with `undefined` on each position,
// the value of `v` below will be `undefined`

Array.from({length:5}, (v) => v); // 

// (5) [undefined, undefined, undefined, undefined, undefined]

Array.from({ length: 5 }, (v, i) => i);  //(value, index)
// [0, 1, 2, 3, 4]

```

파이썬 range(start, end, step)와 비슷한 함수 만들기

```javascript
const range = (start, stop, step) =>
    Array.from({ length: (stop - start) / step + 1 }, (_, i) => start + i * step);

// Generate numbers range 0..4
range(0, 4, 1);
// [0, 1, 2, 3, 4]

// Generate numbers range 1..10 with step of 2
range(1, 10, 2);
// [1, 3, 5, 7, 9]
```
