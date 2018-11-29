# Nibble

## 목적

문장이나 단어를 끄적끄적 적어서 놓을 수 있는 공간을 제공하는 것을 목표로 한다. 그외 학습을 위한 기능을 제공한다.

## 구성

* 공통
  * TypeScript 를 통해 타입을 공유
* Client
  * Vue.js
* Server
  * Express + MongoDB

## 기능

* Auth
* Sentence
* Paragraph
* Tag

### Auth

* 기본 가입 유저와 추가적으로 OAuth로 가입할 수 있도록 제공

### Sentence

* 문장을 저장할 수 있음
* 문장에 대한 학습 기록
* 테스트를 기록할 수 있어서 학습 진행에 도움이 될 수 있도록 제공

### Paragraph

* 여러 문장을 묶어서 단락을 제공
* 문장과 동일하게 학습 및 테스트를 할 수 있도록 제공

### Tag

* 문장 혹은 단락에 여러개의 태그를 붙일 수 있도록 제공