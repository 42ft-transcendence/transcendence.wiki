협업을 더 원할하게 하기 위해서 통일된 포멧으로 개발을 진행하는 것 또한 중요하다고 생각됩니다.

따라서, 린트 설정을 필히 해주시고 개발을 진행해주시길 바랍니다.

기본적으로 nodejs와 npm이 설치되어있음을 가정하고 진행합니다.

# commitlint

nestjs 설치

```
npm i -g @nestjs/cli
```

commitlint 설치

```
npm install -g @commitlint/cli @commitlint/config-conventional
```

## 간단한 테스트

config 파일이 없다면, 다음 명령어로 생성해준다. (레포 공유라서 초기 세팅 되어있을것임)
```
echo "module.exports = {extends: ['@commitlint/config-conventional']}" > commitlint.config.js
```

테스트 코드
```
echo 'foo:bar' | commitlint
```

# eslint

타입스크립트용 eslint 설치
```
npm init @eslint/config
npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint typescript
npm install eslint-config-prettier
```

.eslintrc.cjs 파일이 없다면 프로젝트 루트 디렉토리에 추가
```
/* eslint-env node */
module.exports = {
  extends: ['eslint:recommended', 'plugin:@typescript-eslint/recommended'],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  root: true,
};
```

eslint 실행
```
npx eslint .
```

# prettier

prettier 설치
```
npm install -g --save-dev --save-exact prettier

echo {}> .prettierrc.json
```

prettier를 적용하고 싶지 않은 폴더 혹은 파일들은 ignore로 관리
```
# .prettierignore
# Ignore artifacts:
build
coverage
```

# husky를 통한 git hook 설정

husky 설치
```
npm install husky --save-dev
```

husky 작동
```
npx husky install
```

husky에 commitlint 추가
```
npx husky add .husky/commit-msg  'npx --no -- commitlint --edit ${1}'
```

prettier 추가
```
npm install --save-dev husky lint-staged
npx husky install
npm pkg set scripts.prepare="husky install"
npx husky add .husky/pre-commit "npx lint-staged"
```

package.json에 코드 추가
```
{
  ...,
  "lint-staged": {
    "**/*": "prettier --write --ignore-unknown"
  }
}
```

이렇게 하면 커밋할 때 커밋 검사랑 포멧검사 해줄거예용. vscode에서 커밋할 때, 소스제어 탭에서 커밋하지 마시고, 터미널에서 커밋하시는것을 추천드립니다.