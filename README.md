# py-wheelhouse

`requirements.txt`의 패키지와 그 의존성을 Windows용 wheel로 묶어 Release에 올립니다. PyPI에 접속할 수 없는 PC에서 설치할 때 씁니다.

- `requirements.txt`를 바꿔 master에 push하거나 Actions에서 `wheelhouse`를 직접 실행하면 새 Release가 생깁니다. 직접 실행할 때는 대상 Python 버전을 고를 수 있습니다(기본 3.15).
- Release의 `wheelhouse-py315-win_amd64.zip`을 받아 설치합니다.

  ```powershell
  Expand-Archive wheelhouse-py315-win_amd64.zip wheelhouse
  python -m pip install --no-index --find-links wheelhouse -r wheelhouse\requirements.lock.txt
  ```

- zip 안의 `requirements.lock.txt`에 묶인 패키지 버전이 있습니다.
