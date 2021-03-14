
`n`개의 원소 중 `m` 개를 고르는 모든 조합을 찾는 알고리즘

```c++
// n: 전체 원소의 수
// picked: 지금까지 고른 원소들의 번호
// toPick: 더 고를 원소의 수
// 일 때, 앞으로 toPick 개의 원소를 고르는 모든 방법을 출력한다.
void pick(int n, vector<int>& picked, int toPick) {
    // base case: 더 고를 원소가 없을 때 고른 원소들을 출력한다
    if (toPick == 0) { printPicked(picked); return; }
    // 고를 수 있는 가장 작은 번호를 계산한다
    int smallest = picked.empty() ? 0 : picked.back() + 1;
    // 이 단계에서 원소 하나를 고른다
    for (int next = smallest; next < n; ++next) {
        picked.push_back(next);
        pick(n, picked, toPick - 1);
        picked.pop_back();
    }
}
```


```c++
const int dx[8] = {-1, -1, -1,  1, 1, 1,  0, 0 };
const int dy[8] = {-1,  0,  1, -1, 0, 1, -1, 1 };

bool hasWord(int y, int x, const string& word) {
    // base case 1: 시작 위치가 범위 밖이면 무조건 실패
    if (!inRange(y, x)) return false
    // base case 2: 첫 글자가 일치하지 않으면 실패
    if (board[y][x] != word[0]) return false;
    // base case 3: 단어 길이가 1이면 성공! (because of case 1 and 2)
    if (word.size() == 1) return true;
    // 인접한 여덟 칸을 검사한다
    for (int direction = 0; direction < 8; direction++) {
        int nextY = y + dy[direction], nextX = x + dx[direction];
        // 다음 칸이 범위에 있는지, 첫 글자는 일치하는지 확인할 필요가 없다
        if (hasWord(nextY, nextX, word.substr(1)))
            return true;
    }
    return false;
}
```

## 완전 탐색 레시피

어떤 문제를 완전 탐색으로 해결하기 위해 필요한 과정은 대략 다음과 같습니다. 이
과정이 모든 문제에 항상 적용되는 것은 아닙니다만, 어떤 식으로 문제에 처음 접근
해야 할지에 대한 대략적인 지침은 될 것입니다. 

1. 완전 탐색은 존재하는 모든 답을 하나씩 검사하므로, 걸리는 시간은 가능한 답의
수에 정확히 비례합니다. 최대 크기의 입력을 가정했을 때 답의 개수를 계산하고 이
들을 모두 제한 시간 안에 생성할 수 있을지를 가늠합니다. 만약 시간 안에 계산할
수 없다면 3부의 다른 장에서 소개하는 설계 패러다임을 적용해야 합니다.
2. 가능한 모든 답의 후보를 만드는 과정을 여러 개의 선택으로 나눕니다. 각 선택은
답의 후보를 만드는 과정의 한 조각이 됩니다.
3. 그중 하나의 조각을 선택해 답의 일부를 만들고, 나머지 답을 재귀 호출을 통해 
완성합니다.
4. 조각이 하나밖에 남지 않은 경우, 혹은 하나도 남지 않은 경우에는 답을 생성했으
므로, 이것을 기저 사례로 선택해 처리합니다.
