# py-wheelhouse

Python 패키지와 그 의존성을 OS와 Python 버전별 wheel 묶음으로 만들어 Release에 올립니다. PyPI에 접속할 수 없는 PC에서 설치할 때 씁니다.

| 목록 | 묶음 이름 |
| --- | --- |
| `requirements-local.txt` | `wheelhouse-local-py<버전>-<플랫폼>.zip` |
| `requirements-hub.txt` | `wheelhouse-hub-py<버전>-<플랫폼>.zip` |

- 버전은 Python 3.11~3.15(`py311`~`py315`), 플랫폼은 `win_amd64`와 `linux_x86_64`입니다.
- 목록을 바꿔 master에 push하거나 Actions에서 `wheelhouse`를 직접 실행하면 새 Release가 생깁니다.
- zip 안의 `requirements.lock.txt`에 묶인 패키지 버전이 있습니다.

설치할 PC의 Python 버전과 OS에 맞는 파일을 받아 설치합니다.

```powershell
python --version   # 예: 3.12 → wheelhouse-local-py312-win_amd64.zip
Expand-Archive wheelhouse-local-py312-win_amd64.zip wheelhouse
python -m pip install --no-index --find-links wheelhouse -r wheelhouse\requirements.lock.txt
```

```bash
python3 -m zipfile -e wheelhouse-local-py312-linux_x86_64.zip wheelhouse
python3 -m pip install --no-index --find-links wheelhouse -r wheelhouse/requirements.lock.txt
```
