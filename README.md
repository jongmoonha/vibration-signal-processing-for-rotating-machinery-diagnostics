# 회전기계 진단을 위한 진동 신호처리 — 실습 노트북

*Vibration Signal Processing for Rotating Machinery Diagnostics — Practice Notebooks*

교재 **«회전기계 진단을 위한 진동 신호처리»** 의 실습 저장소입니다. 본문이 인용하는 Jupyter 노트북 13권과 실습 데이터를 담고 있습니다. 설치 없이 Colab 에서 바로 실습하거나, 내 컴퓨터에 내려받아 실행할 수 있습니다.

## 교재 정보

| 항목 | 내용 |
|---|---|
| 제목 | 회전기계 진단을 위한 진동 신호처리 |
| 지은이 | 하종문 (Jong Moon Ha) |
| 펴낸곳 | 부크크 |
| 발행일 | 2026년 12월 24일 |
| ISBN | 979-11-12-42234-7 |
| 판형과 쪽수 | B5, 368쪽 |
| 구입 | [부크크 서점](https://bookk.co.kr/bookStore/6b2bcdf7f0db2367e47279db) |

## 인용

교재나 실습 자료를 인용할 때에는 다음과 같이 적습니다.

- 하종문. (2026). *회전기계 진단을 위한 진동 신호처리*. 부크크.
- Ha, J. M. (2026). *Vibration signal processing for rotating machinery diagnostics* (in Korean). BOOKK.

## 실습 목록

교재의 장과 노트북이 짝을 이룹니다. Colab 단추를 누르면 Colab 으로 이동하여 실습이 가능합니다.

| 교재 | 노트북 | Colab |
|---|---|---|
| 준비 — Python 기초 | [[a_Practice_Python 1] Basics](%5Ba_Practice_Python%201%5D%20Basics.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Ba_Practice_Python%201%5D%20Basics.ipynb) |
| 준비 — 데이터 읽기와 그리기 | [[a_Practice_Python 2] Data Load and Plot](%5Ba_Practice_Python%202%5D%20Data%20Load%20and%20Plot.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Ba_Practice_Python%202%5D%20Data%20Load%20and%20Plot.ipynb) |
| Part I 1장 신호와 주파수 분석 | [[b_basics] a_FFT](%5Bb_basics%5D%20a_FFT.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bb_basics%5D%20a_FFT.ipynb) |
| Part I 2장 필터링 | [[b_basics] b_Filtering](%5Bb_basics%5D%20b_Filtering.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bb_basics%5D%20b_Filtering.ipynb) |
| Part I 3장 시간-주파수 개념 | [[b_basics] c_Time_frequency](%5Bb_basics%5D%20c_Time_frequency.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bb_basics%5D%20c_Time_frequency.ipynb) |
| Part I 4장 포락선 분석 | [[b_basics] d_Envelope](%5Bb_basics%5D%20d_Envelope.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bb_basics%5D%20d_Envelope.ipynb) |
| Part I 5장 진단 응용 입문 | [[b_basics] e_Feature_CWRU_DE_IR](%5Bb_basics%5D%20e_Feature_CWRU_DE_IR.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bb_basics%5D%20e_Feature_CWRU_DE_IR.ipynb) |
| Part II 6장 푸리에 해석 | [[c_advanced] a_Fourier_Series](%5Bc_advanced%5D%20a_Fourier_Series.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20a_Fourier_Series.ipynb) |
| Part II 7장 샘플링과 DFT | [[c_advanced] b_Sampling_DFT](%5Bc_advanced%5D%20b_Sampling_DFT.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20b_Sampling_DFT.ipynb) |
| Part II 8장 스펙트럼 분석 | [[c_advanced] c_Spectrum_Analysis](%5Bc_advanced%5D%20c_Spectrum_Analysis.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20c_Spectrum_Analysis.ipynb) |
| Part II 9장 시간-주파수 분석 | [[c_advanced] d_Time_Frequency](%5Bc_advanced%5D%20d_Time_Frequency.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20d_Time_Frequency.ipynb) |
| Part III 10장 베어링·기어 진단 파이프라인 | [[c_advanced] e_Deconvolution](%5Bc_advanced%5D%20e_Deconvolution.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20e_Deconvolution.ipynb) |
| Part III 10장 베어링·기어 진단 파이프라인 | [[c_advanced] f_Resampling_OrderAnalysis_TSA](%5Bc_advanced%5D%20f_Resampling_OrderAnalysis_TSA.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics/blob/main/%5Bc_advanced%5D%20f_Resampling_OrderAnalysis_TSA.ipynb) |

파일 이름 앞의 대괄호 안에 적힌 `[a_Practice_Python …]` 은 Python 기초, `[b_basics]` 는 수식 없이 FFT 를 활용하는 입문 실습(교재 Part I), `[c_advanced]` 는 교재의 수식을 코드로 구현하는 심화 실습(교재 Part II·III)입니다.

## 실행 방법

### Colab 에서 (설치 없음)

위 표의 Colab 단추를 누르면 Colab 으로 이동하여 실습이 가능합니다. 노트북 첫 셀을 실행하면 실습에 필요한 파일이 자동으로 준비됩니다.

### 내 컴퓨터에서

Python 과 git 이 설치되어 있으면, 아래를 터미널에 붙여 넣는 것으로 첫 실습(1장 FFT)이 열립니다.

```bash
git clone https://github.com/jongmoonha/vibration-signal-processing-for-rotating-machinery-diagnostics.git
cd vibration-signal-processing-for-rotating-machinery-diagnostics
pip install -r requirements.txt
jupyter notebook "[b_basics] a_FFT.ipynb"
```

다른 실습은 마지막 줄의 파일 이름만 바꾸면 됩니다. Python 은 3.12 또는 3.13을 권장합니다. Anaconda 에는 실습에 필요한 librosa, soundfile, EMD-signal 이 들어 있지 않으므로, Anaconda 를 쓰는 경우에도 `pip install -r requirements.txt` 를 한 번 실행합니다.

## 폴더 구성

```
├── [a_Practice_Python …].ipynb   Python 기초 2권
├── [b_basics] ….ipynb            Part I 실습 5권
├── [c_advanced] ….ipynb          Part II·III 실습 6권
├── utils.py                      노트북이 함께 쓰는 공통 함수
├── kurtogram.py                  고속 커토그램 (Antoni 의 MATLAB 코드를 저자가 옮김, 아래 출처)
├── data/                         실습 데이터 (CSV, MP3)
├── requirements.txt              필요한 패키지 목록
├── README.md                     이 문서
└── LICENSE                       이용 조건과 다른 사람의 저작물의 고지
```

## 데이터와 외부 코드의 출처

- 베어링 진동 데이터 `data/data_normal.csv` · `data/data_fault_DE_IR.csv` · `data/data_fault_FE_OR.csv` 는 Case Western Reserve University Bearing Data Center (https://engineering.case.edu/bearingdatacenter) 의 공개 데이터를 CSV 로 변환한 것입니다. 세 파일 모두 부하 1 HP(약 1772 rpm)의 데이터에서 앞의 120,000 샘플(12 kHz 로 10초)을 담았습니다. 학술 인용: Smith, W. A. & Randall, R. B. (2015). Rolling element bearing diagnostics using the Case Western Reserve University data: A benchmark study. *Mechanical Systems and Signal Processing*, 64–65, 100–131.
  - `data/data_normal.csv`: 정상 상태의 데이터 98번(Normal_1). 팬단(Fan End) 가속도계의 신호이며, 48 kHz 로 측정된 데이터를 저역통과 필터 뒤에 4분의 1로 줄여 12 kHz 로 맞춘 것입니다.
  - `data/data_fault_DE_IR.csv`: 데이터 170번(IR014_1). 구동단(Drive End) 베어링에 지름 0.014 inch(약 0.36 mm)의 내륜 결함이 있는 상태에서 팬단(Fan End) 가속도계로 12 kHz 로 측정한 신호입니다.
  - `data/data_fault_FE_OR.csv`: 데이터 316번(OR021@3_1). 팬단(Fan End) 베어링의 3시 방향(하중대 중심인 6시에 직교하는 위치)에 지름 0.021 inch(약 0.53 mm)의 외륜 결함이 있는 상태에서 구동단(Drive End) 가속도계로 12 kHz 로 측정한 신호입니다.
  - 파일 이름의 `DE_IR` 은 구동단 베어링의 내륜 결함, `FE_OR` 은 팬단 베어링의 외륜 결함을 뜻합니다. 결함이 있는 베어링의 위치이며 가속도계의 위치가 아닙니다.
- `kurtogram.py` 는 Jérôme Antoni 의 Fast Kurtogram(MATLAB, 2014, BSD 2-Clause)을 이 교재의 저자가 Python 으로 옮긴 코드입니다. 원 저작권 고지는 파일 머리와 [LICENSE](LICENSE) 에 있습니다.
- `utils.py` 의 `OMEDA` 함수는 Geoff McDonald 의 MATLAB 묶음 Minimum Entropy Deconvolution Multipack (MED, MEDA, OMEDA, MOMEDA, MCKD) (MATLAB Central File Exchange #53484, 2017, BSD 2-Clause, https://www.mathworks.com/matlabcentral/fileexchange/53484) 에 든 `omeda.m`(비반복 해법)을 Python 으로 옮긴 코드입니다. 원 저작권 고지는 함수 위의 주석과 [LICENSE](LICENSE) 에 있습니다. 비반복 해의 원 유도: Cabrelli, C. A. (1985). Minimum entropy deconvolution and simplicity: A noniterative algorithm. *Geophysics*, 50(3), 394–413. 컨볼루션 보정: McDonald, G. L. & Zhao, Q. (2017). Multipoint optimal minimum entropy deconvolution and convolution fix: Application to vibration fault detection. *Mechanical Systems and Signal Processing*, 82, 461–477.
- 엔진 노킹음 `data/knocking.mp3` 와 엔진의 오토래시(auto lash) 결함 시 엔진음 `data/autolash.mp3` 는 YouTube 영상 «[명장명답] 노킹음 원인부터 해결법까지, 참 쉽죠? (+노킹음 구별법 추가)»(채널 «박병일의 명장본색», https://www.youtube.com/watch?v=iuJQQ_4wr1k) 에서 가져온 음원입니다.
- F1 엔진음 `data/f1music.mp3` 는 YouTube 영상 «Playing music with the F1 car engine-Top Gear - BBC»(올린이 masoud shekarchi, BBC Top Gear 방송분, https://www.youtube.com/watch?v=5BaR1Kc62Pk) 에서 가져온 음원입니다.
- `data/data_sample_fft.csv` · `data/data_sample_filtering.csv` · `data/data_filtering_application.csv` 는 교재 실습용으로 만든 합성 신호입니다.

## 노트북이 인용하는 문헌

`[c_advanced] e_Deconvolution` 과 `[c_advanced] f_Resampling_OrderAnalysis_TSA` 의 설명에서 인용한 문헌입니다.

- Antoni, J. (2006). The spectral kurtosis: A useful tool for characterising non-stationary signals. *Mechanical Systems and Signal Processing, 20*(2), 282–307. https://doi.org/10.1016/j.ymssp.2004.09.001
- Antoni, J. (2007). Fast computation of the kurtogram for the detection of transient faults. *Mechanical Systems and Signal Processing, 21*(1), 108–124. https://doi.org/10.1016/j.ymssp.2005.12.002
- Antoni, J., & Randall, R. B. (2006). The spectral kurtosis: Application to the vibratory surveillance and diagnostics of rotating machines. *Mechanical Systems and Signal Processing, 20*(2), 308–331. https://doi.org/10.1016/j.ymssp.2004.09.002
- Bogert, B. P., Healy, M. J. R., & Tukey, J. W. (1963). The quefrency alanysis of time series for echoes: Cepstrum, pseudo-autocovariance, cross-cepstrum, and saphe cracking. In M. Rosenblatt (Ed.), *Proceedings of the Symposium on Time Series Analysis* (pp. 209–243). Wiley.
- Cabrelli, C. A. (1985). Minimum entropy deconvolution and simplicity: A noniterative algorithm. *Geophysics, 50*(3), 394–413. https://doi.org/10.1190/1.1441919
- Donoho, D. L., & Johnstone, I. M. (1994). Ideal spatial adaptation by wavelet shrinkage. *Biometrika, 81*(3), 425–455. https://doi.org/10.1093/biomet/81.3.425
- Fyfe, K. R., & Munck, E. D. S. (1997). Analysis of computed order tracking. *Mechanical Systems and Signal Processing, 11*(2), 187–205. https://doi.org/10.1006/mssp.1996.0056
- Huang, N. E., Shen, Z., Long, S. R., Wu, M. C., Shih, H. H., Zheng, Q., Yen, N.-C., Tung, C. C., & Liu, H. H. (1998). The empirical mode decomposition and the Hilbert spectrum for nonlinear and non-stationary time series analysis. *Proceedings of the Royal Society of London. Series A: Mathematical, Physical and Engineering Sciences, 454*(1971), 903–995. https://doi.org/10.1098/rspa.1998.0193
- McDonald, G. L., & Zhao, Q. (2017). Multipoint optimal minimum entropy deconvolution and convolution fix: Application to vibration fault detection. *Mechanical Systems and Signal Processing, 82*, 461–477. https://doi.org/10.1016/j.ymssp.2016.05.036
- McFadden, P. D. (1987). A revised model for the extraction of periodic waveforms by time domain averaging. *Mechanical Systems and Signal Processing, 1*(1), 83–95. https://doi.org/10.1016/0888-3270(87)90085-9
- Samuel, P. D., & Pines, D. J. (2005). A review of vibration-based techniques for helicopter transmission diagnostics. *Journal of Sound and Vibration, 282*(1–2), 475–508. https://doi.org/10.1016/j.jsv.2004.02.058
- Večeř, P., Kreidl, M., & Šmíd, R. (2005). Condition indicators for gearbox condition monitoring systems. *Acta Polytechnica, 45*(6), 35–43. https://doi.org/10.14311/782
- Wiggins, R. A. (1978). Minimum entropy deconvolution. *Geoexploration, 16*(1–2), 21–35. https://doi.org/10.1016/0016-7142(78)90005-4
- Wu, Z., & Huang, N. E. (2009). Ensemble empirical mode decomposition: A noise-assisted data analysis method. *Advances in Adaptive Data Analysis, 1*(1), 1–41. https://doi.org/10.1142/S1793536909000047

## 이용 조건

이 저장소의 노트북, `utils.py`(`OMEDA` 함수는 제외), 이 README, 교재 실습용으로 만든 합성 신호는 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.ko)(저작자표시-비영리)에 따라 이용할 수 있습니다. 개인 학습, 학교의 수업, 연구처럼 영리를 주된 목적으로 하지 않는 이용이면 출처와 라이선스를 밝히고 고친 경우에는 고쳤다는 사실을 표시하여 자유롭게 이용, 수정, 재배포할 수 있습니다. 영리 목적으로 이용하려면 저작권자의 허락을 미리 받아야 합니다.

위의 «데이터와 외부 코드의 출처»에 적은 자료 가운데 CWRU 베어링 데이터, `kurtogram.py`, `utils.py` 의 `OMEDA` 함수, 음원 세 개는 다른 사람의 저작물이므로 이 조건의 대상이 아니며, 각 자료의 조건을 따릅니다. 자세한 내용은 [LICENSE](LICENSE) 파일에 있습니다.

## 문의

교재의 오탈자, 노트북의 오류, 질문은 이 저장소의 Issues 에 남겨 주세요.
