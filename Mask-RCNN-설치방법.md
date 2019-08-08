## Mask-RCNN 설치 방법
1. Mask-RCNN git clone
    - github - https://github.com/matterport/Mask_RCNN

**2. Requirements install**
    - git clone dir에서 pip install -r requirements.txt 실행
    - anaconda환경에서 시도할 경우 setuptools.egg 관련 에러 발생할 가능성이 존재
    - 에러 발생시 conda install shapely 시도

**3. Requirement 설치 후**
    - python setup.py install 실행

**4. mask_rcnn_coco.h5 파일 다운로드**
    - https://github.com/matterport/Mask_RCNN/releases
    - Mask R-CNN 2.0 첨부파일에 있음
    - git clone한 Mask-RCNN dir로 이동

**5. 현재 활용하는 명령어**
    - Train
        - python samples/balloon/balloon.py train --dataset= PATH설정 --weghts=coco
    - Test
        - 본 git에 있는 test_test.py를 활용
