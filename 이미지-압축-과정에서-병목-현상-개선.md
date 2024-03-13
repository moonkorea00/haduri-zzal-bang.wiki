### 4. 이미지 압축 과정에서 병목 현상 개선
- 사용자는 [range input](https://github.com/moonkorea00/haduri-zzal-bang/blob/main/src/components/common/Range/index.tsx)을 통해 이미지의 해상도를 0부터 1까지 0.02단위로 조절할 수 있습니다. 다만 변경 단위가 작고 민감하게 반응하는 만큼 화질 압축에 따른 렌더링 빈도가 잦아 병목 현상이 발생합니다.
- 사용자에게 해상도를 변경할 수 있는 높은 자유도를 제공하되 병목 현상없는 렌더링을 위해 range input 요소의 onChange 이벤트 핸들러에 debounce를 적용하고 해상도의 변경 주기(15ms)동안의 호출된 마지막 함수만 실행합니다.

- [debounce 로직 보기](https://github.com/moonkorea00/haduri-zzal-bang/blob/main/src/hooks/useDebounceChange.ts)
