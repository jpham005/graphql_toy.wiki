# pnpm
### non-flatten 구조
npm이나 yarn classic으로 설치하면 모든 패키지들을 node_modules 바로 밑에 설치하는데, 이로 인해 소스의 dependency로 명시되지 않은 패키지에 접근할 수 있게 되는 문제가 생긴다.<br/> 
pnpm은 대신 패키지의 의존성을 하위 디렉토리에 설치하고, symbolic link만 걸어주는 방식을 사용한다.
