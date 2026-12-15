# CO3068 - LAB 4
## Môn học: Tính toán song song (TN) (CO3068)
## Học kì: 261
## Lớp: L01
## Sinh viên thực hiện:
1. Nguyễn Mạnh Lân - 2411855
2. Trần Ngọc Luân - 2411980
## Hướng dẫn tìm code:
Phần source code cũng như báo cáo và các file liên quan sẽ được push lên nhánh main của repository này.
## Thông tin về các file quan trọng:
- common.h        : kernels, khởi tạo nguồn nổ, hàm convolution dùng chung
- seq.c           : bản tuần tự
- sync_mpi.c      : bản đồng bộ (MPI_Sendrecv rồi mới tính)
- async_mpi.c     : bản bất đồng bộ (MPI_Isend/Irecv, tính vùng trong khi chờ halo)
- build.sh        : biên dịch
- run_benchmark.sh: chạy so sánh, xuất results.csv
- hosts.txt       : hostfile mẫu (sửa IP/slots)
## Cách chạy chương trình:
```text
./build.sh
./seq 2048 100
OMP_NUM_THREADS=4 mpirun -np 3 --hostfile hosts.txt --map-by ppr:1:node --bind-to none -x OMP_NUM_THREADS ./sync_mpi 2048 100
OMP_NUM_THREADS=4 mpirun -np 3 --hostfile hosts.txt --map-by ppr:1:node --bind-to none -x OMP_NUM_THREADS ./async_mpi 2048 100
./run_benchmark.sh 2048 100      # chạy toàn bộ, kết quả trong results.csv
```
## Lưu ý:
 - Cần copy cả thư mục (đã build) vào CÙNG đường dẫn trên mọi node.
 - Tham số: ./prog [N] [iterations]  (mặc định N=2048, 100 bước).
