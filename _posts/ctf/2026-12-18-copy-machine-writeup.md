---
title: "[Write-up] Copy Machine"
description: "복호화를 해 주지 않는 AES-ECB 서버에서 byte-at-a-time 공격으로 flag를 한 글자씩 알아낸 BlackCat CTF 암호학 문제 풀이"
category: ctf
tags: [BlackCat-CTF, 암호학]
---

BlackCat 정보보안입문 CTF의 암호학 기초 문제 중 AES-ECB를 다룬 Copy Machine을 풀면서 정리한 글이다. ECB가 같은 블록을 같은 암호문으로 만든다는 건 수업에서 펭귄 그림 예시로 본 적이 있는데 그때는 그림 윤곽이 보인다는 정도로만 알고 있었다. 이 문제는 서버가 복호화를 한 번도 해 주지 않는데도 그 성질 하나로 flag를 한 글자씩 알아낼 수 있었다.

## 1. 문제 설명

서버에 hex 문자열을 보내면 아래처럼 암호화해서 돌려준다. hex는 바이트 하나를 16진수 두 자리로 적은 문자열이고 `||`는 앞뒤를 이어 붙인다는 뜻이다.

```
AES-128-ECB( pad( PREFIX || 입력 || FLAG ) )
```

정리하면 서버가 정한 PREFIX 뒤에 내 입력과 FLAG를 차례로 붙이고 길이를 맞춘(pad) 다음 AES-128-ECB로 암호화한다. PREFIX는 접속할 때 한 번 정해지고 접속 내내 바뀌지 않는데 길이는 알려 주지 않는다. 질의는 20,000번까지 할 수 있고 복호화는 해 주지 않는다. 서버 소스 `server.py`가 공개되어 있고 FLAG를 복원하는 것이 목표다.

![Copy Machine 문제 화면](/assets/img/copy-machine/01-problem.png)

## 2. ECB 다시 짚기

AES는 암호화와 복호화에 같은 키를 쓰는 블록 암호로 데이터를 16바이트 단위로 나눠서 암호화한다. 이 16바이트 덩어리를 블록이라고 한다. 블록이 여러 개일 때 어떻게 이어서 암호화할지는 운영 모드가 정하는데 ECB는 블록마다 같은 키로 따로 암호화하는 가장 단순한 방식이다. 블록끼리 서로 영향을 주지 않아서 키가 같으면 같은 평문 블록은 언제나 같은 암호문 블록이 된다.

평문 길이가 16의 배수가 아니면 뒤를 채워야 하는데 이걸 패딩이라고 한다. 이 서버가 쓰는 PKCS7은 n바이트가 모자라면 n이라는 값을 n개 붙이고 길이가 이미 16의 배수면 16바이트짜리 블록을 하나 통째로 더 붙인다. 뒤에서 FLAG 길이를 계산할 때 이 성질을 쓴다.

## 3. 제공 파일 분석

`server.py`에서 암호화하는 부분만 가져왔다.

```python
prefix = os.urandom(random.randint(5, 20))

def oracle(user: bytes) -> bytes:
    return AES.new(KEY, AES.MODE_ECB).encrypt(pkcs7_pad(prefix + user + FLAG))
```

이 부분과 나머지 코드에서 풀이에 필요한 내용을 추렸다.

- PREFIX 길이는 접속할 때마다 5~20바이트 중에서 랜덤으로 정해진다.
- KEY는 서버가 켜질 때 한 번 정해지고 끝까지 알 수 없다.
- 서버는 `>`를 출력한 뒤 hex 한 줄을 받아 암호문을 hex로 돌려준다. 입력은 최대 512바이트다.
- Handler에 `timeout = 120`이 걸려 있어서 120초 동안 아무것도 보내지 않으면 연결이 끊긴다. 끊기면 PREFIX가 바뀌어서 분석을 처음부터 다시 해야 한다.

## 4. 취약점

복호화는 안 되지만 내가 고른 입력은 원하는 만큼 암호화해 준다. 공격자가 평문을 골라서 암호화 결과를 볼 수 있는 이런 상황을 선택 평문 공격이라고 한다. 여기에 ECB의 성질이 겹치면 FLAG를 한 글자씩 맞힐 수 있다.

입력 길이를 조절해 FLAG에서 아직 모르는 글자 하나를 블록의 마지막 칸으로 밀어 넣고 앞의 15칸을 내가 아는 값으로 채우면 그 블록에서 모르는 건 글자 하나뿐이다. 이 글자 자리에 후보 문자를 하나씩 넣어 보면서 같은 암호문 블록이 나오는 경우를 찾으면 된다. 이런 방법을 byte-at-a-time 공격이라고 부른다.

## 5. 공격 시나리오

### PREFIX가 없을 때

```
보낸 입력  AAAAAAAAAAAAAAA        0번 블록 = AAAAAAAAAAAAAAA + (FLAG 첫 글자)
추측 입력  AAAAAAAAAAAAAAA + x    0번 블록 = AAAAAAAAAAAAAAA + x
두 블록의 암호문이 같으면 x = FLAG 첫 글자
```

A를 15개 보내면 0번 블록은 A 15개와 FLAG 첫 글자로 채워진다. 이 블록의 암호문을 기억해 두고 A 15개 뒤에 후보 문자 x를 붙여 보내면서 0번 블록이 아까와 같아지는 x를 찾는다. 같아지면 그 x가 FLAG의 첫 글자다. 다음 글자는 A를 14개 보내서 A 14개, 첫 글자, 둘째 글자가 한 블록에 들어가게 한 뒤 같은 방식으로 찾는다.

### PREFIX가 있을 때

실제로는 PREFIX가 앞에 붙어 있어서 내 입력이 블록 경계에서 시작하지 않는다. 그래서 정렬용 바이트를 몇 개 넣어 PREFIX가 들어 있는 블록을 마저 채운 뒤 내 입력이 몇 번째 블록에서 시작하는지 알아내야 한다. 이 두 값만 알면 나머지는 PREFIX가 없을 때와 같고 비교할 블록 번호만 뒤로 밀린다.

## 6. 단계별 풀이

[Close Call](/ctf/2026/12/close-call-writeup/)을 풀 때 대화창에 반복문을 직접 치다가 들여쓰기를 틀린 적이 있어서 이번에는 접속 코드와 보조 함수를 `helper.py` 파일로 만들어 두고 불러왔다. Windows의 Git Bash에는 nc가 없어서 접속도 파이썬 socket으로 했다. 분석은 대화창에서 한 단계씩 결과를 확인하며 진행했다.

### 6-1. 접속과 보조 함수 준비

```python
import socket, re

HOST = '인스턴스 주소'
PORT = 30000

s = socket.create_connection((HOST, PORT))
f = s.makefile('rb')

def enc(data):
    # data를 hex로 보내고 서버가 돌려준 암호문을 bytes로 받는다
    s.sendall(data.hex().encode() + b'\n')
    while True:
        line = f.readline().decode(errors='ignore')
        if not line:
            raise ConnectionError('연결이 끊겼다')
        m = re.search(r'([0-9a-f]{32,})\s*$', line)
        if m:
            return bytes.fromhex(m.group(1))

def blocks(ct):
    # 암호문을 16바이트씩 잘라 목록으로 만든다
    return [ct[j:j + 16] for j in range(0, len(ct), 16)]

def show(ct):
    # 블록 번호와 함께 한 줄에 하나씩 출력한다
    for j, b in enumerate(blocks(ct)):
        print(j, b.hex())
```

서버는 처음에 배너를 보내고 응답 앞에 `>`를 붙여서 돌려주기 때문에 `enc`는 받은 줄 끝에 있는 32자 이상의 hex만 골라낸다. `makefile('rb')`는 소켓을 파일처럼 다뤄서 `readline`으로 한 줄씩 읽으려고 썼다. `re.search`에 넣은 정규식은 줄 끝에 있는 16진수 문자 32개 이상을 찾는다. 암호문은 최소 한 블록(16바이트, hex로 32자)이라 이렇게 하면 배너나 `>` 같은 다른 글자는 걸러진다.

`blocks`는 암호문을 16바이트씩 자르고 `show`는 블록 번호를 붙여서 한 줄에 하나씩 출력한다. 6-5에서 쓰는 `recover` 함수도 같은 파일에 넣었다.

```python
>>> exec(open('helper.py').read())
```

이 줄을 실행하면 서버에 접속된다. 연결이 끊기기 전에 다음 단계를 바로 이어서 입력했다.

### 6-2. 블록 크기 확인

```python
>>> for k in range(0, 18):
...     print(k, len(enc(b'A' * k)))
...
0 48
1 48
2 48
3 48
4 48
5 48
6 64
7 64
(17까지 64)
```

입력을 늘려도 암호문 길이가 48로 유지되다가 6바이트를 넣었을 때 64로 16만큼 늘었다. 그래서 블록 크기는 16이다.

길이가 늘어난 건 PREFIX, 입력, FLAG를 합친 길이가 16의 배수에 딱 맞으면서 PKCS7이 블록 하나를 통째로 더 붙였기 때문이다. 그러니 6바이트를 넣었을 때 합이 정확히 48이었다. PREFIX + 6 + FLAG = 48이니 PREFIX와 FLAG를 합친 길이는 42가 된다.

### 6-3. PREFIX 정렬 찾기

```python
>>> for k in range(32, 48):
...     bl = blocks(enc(b'A' * k))
...     same = [j for j in range(len(bl) - 1) if bl[j] == bl[j + 1]]
...     if same:
...         i = same[0]
...         print('k =', k, 'i =', i)
...         break
...
k = 42 i = 1
```

A로만 채워진 블록이 두 개 이어서 나오려면 PREFIX 뒤를 블록 경계까지 채운 다음에도 A가 32개 더 있어야 한다. 그래서 A를 32개부터 하나씩 늘려 가며 보냈다. 처음으로 같은 블록이 연달아 나온 건 k가 42일 때였고 그 블록 번호 i는 1이었다. 정렬용 바이트는 42 − 32 = 10개이고 내 데이터는 1번 블록부터 시작한다.

```python
>>> show(enc(b'A' * k))
0 9a7b3ba3e92546618583a40873203baf
1 06588f278d3c251fec12589eb07f3ee1
2 06588f278d3c251fec12589eb07f3ee1
3 d466b93eb5d487c08ea9d818ab99ed53
4 87dec26f8adea13e4c480a5738f354c1
5 df39381253377d9f35a8740747930638
```

1번과 2번 블록의 암호문이 똑같다. 둘 다 평문이 A 16개라서 같은 암호문이 나왔고 ECB의 약점이 그대로 보이는 부분이다.

![show 결과에서 1번과 2번 블록이 같은 화면](/assets/img/copy-machine/02-same-block.png)

```python
>>> p = 16 * i - (k - 32)
>>> p
6
```

PREFIX는 6바이트였다. 0번 블록에 PREFIX 6바이트와 A 10개가 들어가 블록이 꽉 찼고 그 뒤 A 32개가 1번, 2번 블록을 채웠다. `server.py`에서 정한 범위인 5~20 안에 들어가는 값이다.

### 6-4. FLAG 길이 계산

```python
>>> flag_len = 42 - p
>>> flag_len
36
```

FLAG는 36바이트다. 6-3에서 보낸 입력 42바이트까지 더하면 6 + 42 + 36 = 84바이트이고 패딩을 붙이면 96바이트, 블록 6개가 된다. `show`에서 0번부터 5번까지 여섯 줄이 나온 것과 맞는다.

### 6-5. 한 글자씩 맞히기

```python
def recover(k, i):
    align = b'A' * (k - 32)
    known = b''
    charset = bytes(range(0x20, 0x7f))
    while not known.endswith(b'}'):
        fill = b'A' * (15 - len(known) % 16)
        idx = i + len(known) // 16
        target = blocks(enc(align + fill))[idx]
        for x in charset:
            guess = align + fill + known + bytes([x])
            if blocks(enc(guess))[idx] == target:
                known += bytes([x])
                print(known)
                break
        else:
            print('맞는 글자를 못 찾았다:', known)
            break
    return known
```

함수에 쓰인 값은 이렇다.

- align: 6-3에서 구한 정렬용 바이트 10개다. 이걸 먼저 넣어야 내 입력이 1번 블록 시작에 맞춰진다.
- fill: A의 개수를 조절해서 아직 모르는 다음 글자가 항상 블록의 마지막 칸에 오게 한다.
- idx: 그 글자가 들어가는 블록 번호다. 찾은 글자가 16개가 될 때마다 다음 블록으로 넘어간다.
- target: align과 fill만 보냈을 때 나온 그 블록의 암호문이다. 정답 글자가 들어 있다.
- guess: 마지막 칸에 후보 문자 x를 직접 넣은 입력이다. 이때 나온 블록이 target과 같으면 x가 정답이다.

마지막의 `else`는 `for`에 붙은 `else`라서 `break` 없이 반복이 끝났을 때만 실행된다. 후보 95개를 다 넣어 봐도 맞는 글자가 없으면 여기서 멈추게 했다.

```python
>>> flag = recover(k, i)
b'B'
b'BC'
b'BC{'
...
b'BC{********************************'
b'BC{********************************}'
>>> len(flag)
36
```

후보는 키보드로 칠 수 있는 출력 가능한 문자 95개만 넣었다. 글자 하나에 target을 구하는 1번과 후보 95번, 많아야 96번이라 36글자를 다 찾아도 3,500번을 넘지 않고 한도 20,000번 안에 충분히 들어온다. 찾은 FLAG 길이도 6-4에서 계산한 36과 같다.

![FLAG가 한 글자씩 늘어나는 화면](/assets/img/copy-machine/03-flag.png)

## 7. 최종 FLAG

```
BC{********************************}
```

대회가 상시 열려 있어서 flag는 가렸다.

## 배운 점

ECB에서 같은 평문 블록이 같은 암호문이 된다는 성질은 그림의 윤곽이 보이는 정도로 끝나지 않는다. 공격자가 입력을 골라 암호화할 수 있으면 비밀값을 한 글자씩 복원하는 데까지 쓰인다. 길이를 모르는 PREFIX도 같은 블록 두 개가 처음 나타나는 지점만 보면 알아낼 수 있고 암호문 길이가 바뀌는 지점을 보면 FLAG 길이도 계산할 수 있다.

이런 공격을 막으려면 ECB 대신 IV(암호화할 때마다 바뀌는 초기값)를 쓰는 CBC나 인증까지 해 주는 GCM 같은 모드를 써야 하고 사용자 입력과 비밀값을 같은 블록에 섞어 암호화하는 구조도 피해야 한다.

## 느낀 점

서버가 복호화를 아예 해 주지 않으니 처음에는 flag를 어떻게 얻는지 감이 안 왔는데 암호화 결과를 비교하는 것만으로 한 글자씩 맞힐 수 있다는 게 신기했다. 키를 알아낸 것도 아니고 암호를 깬 것도 아닌데 모드 하나를 잘못 고른 것만으로 비밀이 새어 나간다. 이번에는 Close Call에서 들여쓰기로 헤맨 경험 덕분에 함수를 파일로 빼 두고 시작해서 크게 막히지 않았다. 앞으로도 반복 작업은 파일로 미리 정리해 두고 분석은 한 단계씩 확인하면서 해야겠다.

## 참고 자료

- [The Cryptopals Crypto Challenges, Set 2 Challenge 14: Byte-at-a-time ECB decryption (Harder)](https://cryptopals.com/sets/2/challenges/14)
