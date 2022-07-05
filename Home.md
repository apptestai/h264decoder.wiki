어떤 것이 원인이고 어떤 것이 해결한 것인지 모르겠으나.
1. pybind11을 conda로 설치하였고
2. 기존에 만들어진 build 폴더 아래를 모두 삭제하고 
3. cd build 한 후 
4. 아래와 같이 "로 묶어서 실행시키니 build가 되었다. 

`  cmake "-DCMAKE_TOOLCHAIN_FILE=..\..\vcpkg\scripts\buildsystems\vcpkg.cmake"  .. `


--상단에서 할 때는 아래와 같이 한다. 

`>python setup.py build_ext --cmake-args="-DCMAKE_TOOLCHAIN_FILE=..\\vcpkg\\scripts\\buildsystems\\vcpkg.cmake"`

`>pip  install -e .`