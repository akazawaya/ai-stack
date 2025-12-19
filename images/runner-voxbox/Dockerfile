FROM gpustack/runner:cuda12.8-voxbox0.0.20

COPY faster_whisper.py /usr/local/lib/python3.12/dist-packages/vox_box/backends/stt/faster_whisper.py
RUN python -m py_compile /usr/local/lib/python3.12/dist-packages/vox_box/backends/stt/faster_whisper.py
