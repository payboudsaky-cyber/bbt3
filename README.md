# bbt3

Họ và tên: Kouson Mosaky

NHIỆM VỤ 1: THIẾT KẾ CƠ SỞ DỮ LIỆU QUẢN LÝ TIỆM CẦM ĐỒ

1.1. Phân tích bài toán và các thực thể chính

Hệ thống được thiết kế để quản lý quy trình cầm cố tài sản, theo dõi các khoản vay và tính toán lãi suất linh hoạt theo thời gian. Các thực thể cốt lõi bao gồm:

Khách hàng (Customers): Lưu trữ thông tin cá nhân của người đến giao dịch (Họ tên, CCCD, Số điện thoại).

Hợp đồng (Contracts): Thực thể trung tâm quản lý khoản vay gốc, ngày lập và các mốc thời gian quan trọng để tính lãi (Deadline 1, Deadline 2).

Tài sản (Assets): Thông tin chi tiết về hiện vật thế chấp, giá trị định giá và tình trạng của tài sản.

Nhật ký giao dịch (Audit Log): Lưu trữ lịch sử mỗi lần đóng tiền của khách hàng, giúp theo dõi dòng tiền và trạng thái dư nợ thực tế.

1.2. Sơ đồ thực thể mối quan hệ (ERD)

Chi tiết các mối quan hệ:

Khách hàng ➔ Hợp đồng (1:N): Một khách hàng có thể mở nhiều hợp đồng vay vốn khác nhau.

Hợp đồng ➔ Tài sản (1:N): Một khoản vay có thể được bảo đảm bằng một hoặc danh sách nhiều tài sản đi kèm.

Hợp đồng ➔ Nhật ký (1:N): Một hợp đồng phát sinh nhiều lần thanh toán lãi hoặc gốc theo chu kỳ.

<img width="960" height="540" alt="{3F23331E-A35A-45E3-B472-DEB2271AD844}" src="https://github.com/user-attachments/assets/b1652bec-7b4b-479d-b217-b151336dd748" />


1.3. Cài đặt cấu trúc bảng (SQL Scripts)

Dưới đây là mã SQL để tạo cấu trúc 4 bảng chính đã được chuẩn hóa mức 3 (3NF):
SQL

    -- 1. Bảng Khách hàng
    CREATE TABLE KhachHang (
        MaKH INT PRIMARY KEY IDENTITY(1,1),
        HoTen NVARCHAR(100) NOT NULL,
        SoCCCD VARCHAR(20) UNIQUE,
        SoDienThoai VARCHAR(15)
    );
    
    -- 2. Bảng Hợp đồng
    CREATE TABLE HopDong (
        MaHD INT PRIMARY KEY IDENTITY(1,1),
        MaKH INT FOREIGN KEY REFERENCES KhachHang(MaKH),
        SoTienVay DECIMAL(18,2) NOT NULL,
        NgayLap DATETIME DEFAULT GETDATE(),
        Deadline1 DATETIME, -- Mốc tính lãi đơn
        Deadline2 DATETIME, -- Mốc tính lãi kép/Thanh lý
        TrangThai NVARCHAR(50) DEFAULT N'Đang vay'
    );
    
    -- 3. Bảng Tài sản
    CREATE TABLE TaiSan (
        MaTS INT PRIMARY KEY IDENTITY(1,1),
        MaHD INT FOREIGN KEY REFERENCES HopDong(MaHD),
        TenTaiSan NVARCHAR(255),
        GiaTriDinhGia DECIMAL(18,2),
        IsSold BIT DEFAULT 0 -- 0: Còn kho, 1: Đã thanh lý
    );
    
    -- 4. Bảng Nhật ký giao dịch
    CREATE TABLE LogGiaoDich (
        MaLog INT PRIMARY KEY IDENTITY(1,1),
        MaHD INT FOREIGN KEY REFERENCES HopDong(MaHD),
        NgayGiaoDich DATETIME DEFAULT GETDATE(),
        SoTien DECIMAL(18,2),
        NoiDung NVARCHAR(255)
    );

<img width="960" height="540" alt="{E286B79F-05FD-4461-AB2B-3DA315769826}" src="https://github.com/user-attachments/assets/7b1f2e14-dd5f-44ee-ad2e-379fee342f10" />


NHIỆM VỤ 2: CÀI ĐẶT CÁC NGHIỆP VỤ (EVENTS)
2.1. Event 1: Tiếp nhận hợp đồng và Thiết lập thời hạn

Mô tả: Stored Procedure này dùng để tạo một hợp đồng cầm đồ mới. Điểm quan trọng là hệ thống tự động tính toán ngày Deadline 1 (sau 30 ngày) và Deadline 2 (sau 45 ngày) dựa trên ngày lập hợp đồng thực tế. Điều này giúp quản lý việc chuyển đổi từ lãi đơn sang lãi kép một cách chính xác.

    CREATE PROCEDURE sp_TaoHopDongMoi
        @MaKH INT,
        @SoTienVay DECIMAL(18,2),
        @TenTS NVARCHAR(255),
        @GiaTriTS DECIMAL(18,2)
    AS
    BEGIN
        DECLARE @MaHD INT;
    
        -- 1. Thêm hợp đồng mới với ngày Deadline tự động
        INSERT INTO HopDong (MaKH, SoTienVay, NgayLap, Deadline1, Deadline2, TrangThai)
        VALUES (@MaKH, @SoTienVay, GETDATE(), DATEADD(DAY, 30, GETDATE()), DATEADD(DAY, 45, GETDATE()), N'Đang vay');
    
        SET @MaHD = SCOPE_IDENTITY();
    
        -- 2. Thêm thông tin tài sản thế chấp
        INSERT INTO TaiSan (MaHD, TenTaiSan, GiaTriDinhGia)
        VALUES (@MaHD, @TenTS, @GiaTriTS);
    
        PRINT N'Đã tạo thành công hợp đồng số: ' + CAST(@MaHD AS VARCHAR);
    END;

<img width="960" height="540" alt="{89606F9E-63A9-4BBD-92F9-D0EFBE3718B1}" src="https://github.com/user-attachments/assets/2e6f75dc-1cfa-46cf-ad2a-99c467f61149" />

2.2. Event 2: Hàm tính lãi suất tự động (Lãi đơn và Lãi kép)

Mô tả: Xây dựng một Scalar-valued Function để tính toán tổng dư nợ (Gốc + Lãi) của một hợp đồng tại thời điểm bất kỳ.

Giai đoạn 1 (Trước Deadline 1): Áp dụng lãi đơn với mức phí 5.000đ/1.000.000đ mỗi ngày (tương đương 0.5%/ngày).

Giai đoạn 2 (Sau Deadline 1): Nếu quá hạn 30 ngày đầu, hệ thống tự động chuyển sang tính lãi kép trên tổng nợ đã tích lũy để phản ánh đúng giá trị rủi ro.


      CREATE FUNCTION fn_TinhTongNo (@MaHD INT, @NgayKiemTra DATETIME)
      RETURNS DECIMAL(18,2)
      AS
      BEGIN
          DECLARE @Goc DECIMAL(18,2), @NgayLap DATETIME, @DL1 DATETIME;
          DECLARE @TongNo DECIMAL(18,2), @SoNgayVay INT, @SoNgayQuaHan INT;
      
          -- Lấy dữ liệu gốc từ hợp đồng
          SELECT @Goc = SoTienVay, @NgayLap = NgayLap, @DL1 = Deadline1 
          FROM HopDong WHERE MaHD = @MaHD;
      
          SET @SoNgayVay = DATEDIFF(DAY, @NgayLap, @NgayKiemTra);
      
          IF (@NgayKiemTra <= @DL1)
          BEGIN
              -- Tính lãi đơn: 0.5% mỗi ngày trên vốn gốc
              SET @TongNo = @Goc + (@Goc * 0.005 * @SoNgayVay);
          END
          ELSE
          BEGIN
              -- Tính lãi kép: Gốc + Lãi đơn 30 ngày đầu, sau đó tính lãi chồng lãi
              DECLARE @NoTaiDL1 DECIMAL(18,2) = @Goc + (@Goc * 0.005 * 30);
              SET @SoNgayQuaHan = DATEDIFF(DAY, @DL1, @NgayKiemTra);
              SET @TongNo = @NoTaiDL1 * POWER(1 + 0.005, @SoNgayQuaHan);
          END
      
          RETURN @TongNo;
      END;

<img width="960" height="540" alt="{454D3B93-BEFD-47F0-B4B5-544E92D8CE16}" src="https://github.com/user-attachments/assets/eb5f85ad-7155-476c-9fa0-8a0b1d50c78f" />

thêm thông tin

      -- 1. Thêm dữ liệu khách hàng mẫu
      INSERT INTO KhachHang (HoTen, SoCCCD, SoDienThoai)
      VALUES 
      (N'aiy vilasack ', '0123456789', '0901234567'),
      (N'Mosaky pay ', '9876543210', '0908887776');
      
      -- 2. Sử dụng Procedure để tạo hợp đồng cho khách hàng số 1
      -- Giả sử khách vay 10.000.000đ, thế chấp iPhone 15 Pro Max
      EXEC sp_TaoHopDongMoi 
          @MaKH = 1, 
          @SoTienVay = 10000000, 
          @TenTS = N'iPhone 15 Pro Max', 
          @GiaTriTS = 25000000;
      
      -- 3. Kiểm tra dữ liệu sau khi thêm
      SELECT * FROM KhachHang;
      SELECT * FROM HopDong;
      SELECT * FROM TaiSan;

<img width="960" height="540" alt="{320464A9-AC49-4211-9258-964168ACF75E}" src="https://github.com/user-attachments/assets/bcd8eba7-c889-4c8b-989c-7391bf2cd2ed" />


      SELECT dbo.fn_TinhTongNo(1, GETDATE()) AS TongNoHienTai;

<img width="960" height="540" alt="{869A117D-D72A-4CF8-9385-D8C76C8B5372}" src="https://github.com/user-attachments/assets/4aa1edb9-4818-4186-b9f5-dfdf0c5815fa" />


Event 3: Xử lý trả nợ và hoàn trả tài sản

Mô tả: Store Procedure xử lý khi khách hàng đến thanh toán. Hệ thống thực hiện các bước kiểm tra nghiêm ngặt:

Kiểm tra tài sản đã bị thanh lý (IsSold) chưa? Nếu rồi thì không thu tiền.

Nếu chưa thanh lý: Tính tổng nợ, trừ số tiền khách trả và cập nhật trạng thái hợp đồng.

Đưa ra danh sách gợi ý các tài sản khách có thể nhận lại dựa trên điều kiện: Giá trị tài sản còn lại >= Dư nợ còn lại.


      CREATE PROCEDURE sp_XuLyTraNo
          @MaHD INT,
          @SoTienTra DECIMAL(18,2)
      AS
      BEGIN
          -- 1. Kiểm tra tài sản đã bị bán (thanh lý) chưa
          IF EXISTS (SELECT 1 FROM TaiSan WHERE MaHD = @MaHD AND IsSold = 1)
          BEGIN
              PRINT N'Thông báo: Tài sản đã bị thanh lý sau Deadline 2. Không thu tiền, không trả đồ.';
              RETURN;
          END
      
          -- 2. Tính toán nợ và cập nhật
          DECLARE @TongNoHT DECIMAL(18,2) = dbo.fn_TinhTongNo(@MaHD, GETDATE());
          DECLARE @DuNoConLai DECIMAL(18,2) = @TongNoHT - @SoTienTra;
      
          -- Ghi nhật ký LOG
          INSERT INTO LogGiaoDich (MaHD, NgayGiaoDich, SoTien, NoiDung)
          VALUES (@MaHD, GETDATE(), @SoTienTra, N'Khách trả nợ. Dư nợ còn lại: ' + CAST(@DuNoConLai AS VARCHAR));
      
          -- 3. Cập nhật trạng thái hợp đồng
          IF (@DuNoConLai <= 0)
          BEGIN
              UPDATE HopDong SET TrangThai = N'Đã thanh toán đủ' WHERE MaHD = @MaHD;
              PRINT N'Kết quả: Đã thanh toán đủ. Hợp đồng hoàn tất.';
          END
          ELSE
          BEGIN
              UPDATE HopDong SET TrangThai = N'Đang trả góp' WHERE MaHD = @MaHD;
              PRINT N'Kết quả: Đã ghi nhận. Dư nợ còn lại: ' + CAST(@DuNoConLai AS VARCHAR);
          END

        -- 4. Gợi ý trả lại tài sản (Theo điều kiện trong đề bài)
        PRINT N'--- Danh sách tài sản gợi ý trả lại cho khách ---';
        SELECT TenTaiSan, GiaTriDinhGia 
        FROM TaiSan 
        WHERE MaHD = @MaHD AND GiaTriDinhGia >= @DuNoConLai;
        END;

<img width="960" height="540" alt="{AF6A1754-EEF2-412C-824C-6441804F5EF0}" src="https://github.com/user-attachments/assets/2d2ade60-f5e4-4dee-a1f0-737e64dad0e0" />

    EXEC sp_XuLyTraNo @MaHD = 1, @SoTienTra = 500000;
    SELECT * FROM LogGiaoDich;


<img width="960" height="540" alt="{F5A52A0E-A073-4017-835C-32AF73B0C149}" src="https://github.com/user-attachments/assets/de4469ad-a939-4630-813a-eaae0996751f" />

Event 4: Truy vấn danh sách nợ xấu (Nợ khó đòi)

Mô tả: Hệ thống thực hiện truy vấn các hợp đồng đã quá hạn trả nợ (vượt quá mốc Deadline 1) mà khách hàng chưa hoàn tất thanh toán. Kết quả truy vấn bao gồm thông tin chi tiết về khách hàng, số ngày quá hạn, tổng dư nợ hiện tại (bao gồm gốc và lãi tính đến ngày hôm nay) và dự báo tổng số nợ khách phải trả sau 1 tháng nữa để cửa hàng có phương án xử lý kịp thời.


      -- Sử dụng View để dễ dàng truy vấn danh sách nợ xấu bất cứ lúc nào
      CREATE VIEW v_DanhSachNoXau AS
      SELECT 
          kh.HoTen AS [Tên Khách Hàng], 
          kh.SoDienThoai AS [Số Điện Thoại], 
          hd.SoTienVay AS [Tiền Vay Gốc], 
          DATEDIFF(DAY, hd.Deadline1, GETDATE()) AS [Số Ngày Quá Hạn],
          -- Gọi Function đã viết ở Event 2 để tính nợ hiện tại
          dbo.fn_TinhTongNo(hd.MaHD, GETDATE()) AS [Tổng Nợ Hiện Tại],
          -- Dự báo tổng nợ sau 1 tháng nữa (30 ngày tiếp theo)
          dbo.fn_TinhTongNo(hd.MaHD, DATEADD(MONTH, 1, GETDATE())) AS [Nợ Sau 1 Tháng]
      FROM HopDong hd
      JOIN KhachHang kh ON hd.MaKH = kh.MaKH
      WHERE GETDATE() > hd.Deadline1 
        AND hd.TrangThai <> N'Đã thanh toán đủ'; -- Chỉ lấy những hợp đồng chưa trả xong

<img width="960" height="540" alt="{38E22493-5B2B-4FEA-B474-7C5C36F64CD8}" src="https://github.com/user-attachments/assets/e03bc2ba-0853-4a7b-b07e-b389c1a4ad82" />


    SELECT * FROM v_DanhSachNoXau;

<img width="960" height="540" alt="{2DB60AB6-37F9-4EC5-82AA-CE449A9FACDA}" src="https://github.com/user-attachments/assets/b538509e-7abf-48f8-8e75-94e2ab832344" />


 Event 5: Quản lý Thanh lý tài sản (Triggers tự động)

Mô tả: Để tối ưu hóa việc quản lý, hệ thống sử dụng Trigger nhằm tự động cập nhật trạng thái của hợp đồng và tài sản mà không cần sự can thiệp thủ công:

Tự động chuyển trạng thái hợp đồng sang "Quá hạn (nợ xấu)" ngay khi ngày hiện tại vượt quá Deadline 1.

Tự động chuyển trạng thái tài sản sang "Sẵn sàng thanh lý" khi vượt quá Deadline 2.

Khi trạng thái hợp đồng chuyển sang "Đã thanh lý", hệ thống sẽ cập nhật trạng thái tài sản tương ứng thành "Đã bán thanh lý".


    CREATE TRIGGER trg_QuanLyTrangThaiTuDong
    ON HopDong
    AFTER UPDATE, INSERT
    AS
    BEGIN
        -- 1. Tự động cập nhật trạng thái Nợ Xấu khi quá Deadline 1
        UPDATE HopDong
        SET TrangThai = N'Quá hạn (nợ xấu)'
        WHERE MaHD IN (SELECT MaHD FROM inserted)
          AND GETDATE() > Deadline1 
          AND TrangThai = N'Đang vay';
    
        -- 2. Tự động chuyển tài sản sang trạng thái Sẵn sàng thanh lý khi quá Deadline 2
        UPDATE TaiSan
        SET TrangThaiTS = N'Sẵn sàng thanh lý'
        WHERE MaHD IN (SELECT MaHD FROM inserted)
          AND MaHD IN (SELECT MaHD FROM HopDong WHERE GETDATE() > Deadline2);
    
        -- 3. Cập nhật trạng thái tài sản khi hợp đồng đã được xử lý thanh lý xong
        UPDATE TaiSan
        SET TrangThaiTS = N'Đã bán thanh lý', IsSold = 1
        WHERE MaHD IN (SELECT MaHD FROM inserted WHERE TrangThai = N'Đã thanh lý');
    END;

📍 ວິທີການແຄັບຮູບ ແລະ ຈັດວາງ:

<img width="960" height="540" alt="{824F8F5E-BCB4-4E20-B83B-D0CF3EE13A21}" src="https://github.com/user-attachments/assets/b084af1b-c60b-4d6e-99d7-5f9901272f26" />


    UPDATE HopDong SET TrangThai = N'Đã thanh lý' WHERE MaHD = 3;
    SELECT * FROM TaiSan WHERE MaHD = 3;

<img width="960" height="540" alt="{38A09DCE-6EB2-44D4-A916-A0AAD90AE16E}" src="https://github.com/user-attachments/assets/0757e6be-bf80-4ab2-89be-cc02c111bc1b" />


4. CÁC SỰ KIỆN BỔ SUNG (ADDITIONAL LOGIC)
4.1. Sự kiện Gia hạn hợp đồng ( gia hạn để tránh lãi kép)

Mô tả: Đây là nghiệp vụ quan trọng khi khách hàng chưa đủ khả năng tất toán nợ gốc nhưng muốn tránh việc bị tính lãi kép sau khi quá hạn Deadline 1. Khách hàng sẽ đóng toàn bộ số tiền lãi phát sinh tính đến thời điểm hiện tại. Sau đó, hệ thống sẽ tự động dời mốc Deadline 1 và Deadline 2 sang một kỳ hạn mới (ví dụ: thêm 30 ngày), giúp khách hàng quay lại trạng thái tính lãi đơn bình thường.


    CREATE PROCEDURE sp_GiaHanHopDong
        @MaHD INT,
        @SoNgayGiaHan INT,
        @NguoiThu NVARCHAR(100)
    AS
    BEGIN
        -- 1. Tính số tiền lãi khách phải đóng để được gia hạn
        DECLARE @TongNoHienTai DECIMAL(18,2) = dbo.fn_TinhTongNo(@MaHD, GETDATE());
        DECLARE @VonGoc DECIMAL(18,2);
        SELECT @VonGoc = SoTienVay FROM HopDong WHERE MaHD = @MaHD;
        
        DECLARE @TienLaiPhaiDong DECIMAL(18,2) = @TongNoHienTai - @VonGoc;
    
        -- 2. Ghi nhật ký đóng tiền lãi vào Audit Log
        INSERT INTO LogGiaoDich (MaHD, NgayGiaoDich, SoTien, NoiDung)
        VALUES (@MaHD, GETDATE(), @TienLaiPhaiDong, N'Đóng lãi để gia hạn. Người thu: ' + @NguoiThu);
    
        -- 3. Tiến hành dời Deadline
        UPDATE HopDong
        SET Deadline1 = DATEADD(DAY, @SoNgayGiaHan, GETDATE()),
            Deadline2 = DATEADD(DAY, @SoNgayGiaHan + 15, GETDATE()),
            TrangThai = N'Đang vay' -- Đưa về trạng thái bình thường
        WHERE MaHD = @MaHD;
    
        PRINT N'Hợp đồng ' + CAST(@MaHD AS VARCHAR) + N' đã gia hạn thành công. Deadline 1 mới: ' + CAST(DATEADD(DAY,         @SoNgayGiaHan, GETDATE()) AS VARCHAR);
        END;

<img width="960" height="540" alt="{28613A12-E139-49C2-8119-07FDB4776FC3}" src="https://github.com/user-attachments/assets/5dd8d4bf-c29f-4a15-bddb-a6f93f4eaa24" />


4.2. Nhật ký hợp đồng (Audit Log) - Theo dõi dòng tiền

Mô tả: Để đảm bảo tính minh bạch và tránh việc mất dấu vết dòng tiền (Data Loss), hệ thống tuyệt đối không sử dụng phương pháp ghi đè (Overwrite) lên tổng nợ. Thay vào đó, mọi giao dịch dù lớn hay nhỏ đều được ghi nhận vào bảng LogGiaoDich. Điều này cho phép quản trị viên có thể truy xuất lịch sử trả nợ của khách hàng tại bất kỳ thời điểm nào.

Cấu trúc bảng Log (Đã thiết lập ở Nhiệm vụ 1):

NgayGiaoDich: Thời điểm khách trả tiền.

SoTien: Số tiền thực thu.

NoiDung: Ghi chú chi tiết (Ai thu, trả lãi hay trả gốc).

Truy vấn lịch sử dòng tiền của một hợp đồng:


    -- Ví dụ: Xem lịch sử trả nợ của hợp đồng số 1
    SELECT NgayGiaoDich, SoTien, NoiDung 
    FROM LogGiaoDich 
    WHERE MaHD = 1 
    ORDER BY NgayGiaoDich DESC;
    
<img width="960" height="540" alt="{A67C4E51-9871-4850-99B6-F46D0721B2FF}" src="https://github.com/user-attachments/assets/9a81d741-5f33-42e3-8f44-2ebce43deb18" />

