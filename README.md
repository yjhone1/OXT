# Hangul Writer OXT

Apache OpenOffice Writer에서 HWP/HWPX 문서를 불러오는 비공식 확장 모듈입니다.

## 다운로드

[HangulWriter-0.3.2.oxt 다운로드](https://github.com/yjhone1/OXT/raw/refs/heads/main/HangulWriter-0.3.2.oxt)

## 설치

1. 위 OXT 파일을 다운로드합니다.
2. OpenOffice의 **도구 → 확장 관리자 → 추가**에서 OXT 파일을 선택합니다.
3. OpenOffice를 완전히 종료하고 다시 실행합니다.
4. **파일 → 열기**에서 원본 HWP/HWPX 문서를 선택합니다.

## 0.3.2 변경 사항

- 그림을 일괄 전경으로 겹치던 동작 수정; 원본 글 흐름 설정 반영
- 투명 PNG의 사각형 배제·위아래 배치에서 실제 글자/그림 비겹침 검사
- 중첩 표 뒤에 기록된 상위 문단 그림의 소유권과 공간 중복 계산 수정
- 기본 타원 주석 도형 보존

- 원본 구역별 용지 크기·방향·상하좌우 여백 적용
- 머리말·꼬리말 예약 공간을 본문 여백과 분리
- 제본 여백과 맞쪽 페이지 설정 반영
- 59개 단위 검사와 실제 Writer 설정값·ODT 저장/재열기 검사 통과
- 기존 10개 문서 출력 비교 통과; 추가 양식 2개 한 쪽 출력 확인

## 지원 범위

편집본은 ODT로 저장하세요. HWP 바이너리 저장은 지원하지 않습니다. 여러 구역의 용지 설정이 있는 문서는 HWPX 재저장을 거부하므로 ODT를 사용하세요.

복잡한 도형·다단·글꼴·실제 머리말/꼬리말 내용과 원본 배치에는 차이가 남을 수 있습니다. 원본과 동일한 표시를 보장하지 않습니다. Fasoo DRM 및 암호화 문서는 지원하지 않습니다.

OXT 내부에 구현 소스(Python)와 LICENSE/NOTICE가 포함되어 있습니다. Apache OpenOffice 및 한컴오피스의 공식 배포 확장이 아닙니다.

무결성 확인 파일: [HangulWriter-0.3.2.oxt.sha256](HangulWriter-0.3.2.oxt.sha256)
