# 피아노 음원

`note1.mp3` ~ `note13.mp3`: 가온 도(C4)부터 한 옥타브 위 도(C5)까지 반음 13개.

## 출처와 라이선스

- 원본: **Salamander Grand Piano** (Yamaha C5) © Alexander Holm
- 라이선스: [Creative Commons Attribution 3.0 (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/)
- 받은 곳: [Tone.js audio 저장소의 salamander 폴더](https://github.com/Tonejs/audio/tree/master/salamander)

## 변경 사항

원본은 단3도 간격(C, D♯, F♯, A)으로만 녹음되어 있어, 사이 음은 가장 가까운 원본을 ±1반음 옮겨 만들었습니다.

| 파일 | 음 | 원본 | 조정 |
|---|---|---|---|
| note1 | 도 C4 | C4 | 0 |
| note2 | 도♯ C♯4 | C4 | +1 |
| note3 | 레 D4 | D♯4 | −1 |
| note4 | 레♯ D♯4 | D♯4 | 0 |
| note5 | 미 E4 | D♯4 | +1 |
| note6 | 파 F4 | F♯4 | −1 |
| note7 | 파♯ F♯4 | F♯4 | 0 |
| note8 | 솔 G4 | F♯4 | +1 |
| note9 | 솔♯ G♯4 | A4 | −1 |
| note10 | 라 A4 | A4 | 0 |
| note11 | 라♯ A♯4 | A4 | +1 |
| note12 | 시 B4 | C5 | −1 |
| note13 | 도 C5 | C5 | 0 |

그 밖에: 3.2초로 자르고 끝부분 페이드아웃, 모노 변환, 원본별 최대 음량을 −3dBFS로 맞춤, 96kbps MP3로 인코딩.

생성 명령(예: note2):

```bash
ffmpeg -i C4.mp3 -af "asetrate=44100*2^(1/12),aresample=44100,atrim=0:3.2,asetpts=N/SR/TB,volume=5dB,afade=t=out:st=1.9:d=1.3" -ac 1 -b:a 96k note2.mp3
```
