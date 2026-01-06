#include <iostream>
#include <cstdlib>
#include <iomanip> // Thu vien de canh le bang
using namespace std;

class TroChoiCaro {
private:
    char** bang;  // Bang caro
    int kichThuoc; // Kich thuoc bang
    char kyHieuNguoiChoi1, kyHieuNguoiChoi2; // Ky hieu cua hai nguoi choi
    char nguoiChoiHienTai; // Nguoi choi hien tai

public:
    // Ham khoi tao
    TroChoiCaro(int kT) {
        kichThuoc = kT;
        bang = new char*[kichThuoc];
        for (int i = 0; i < kichThuoc; i++) {
            bang[i] = new char[kichThuoc];
            for (int j = 0; j < kichThuoc; j++) {
                bang[i][j] = '-';
            }
        }
    }

    // Ham giai phong bo nho
    ~TroChoiCaro() {
        for (int i = 0; i < kichThuoc; i++) {
            delete[] bang[i];
        }
        delete[] bang;
    }

    // Ham hien thi bang
    void hienThiBang() {
        cout << "   ";
        for (int i = 0; i < kichThuoc; i++) {
            cout << setw(2) << i + 1 << " "; // In ra so cot
        }
        cout << endl;

        for (int i = 0; i < kichThuoc; i++) {
            cout << setw(2) << i + 1 << " "; // In ra so hang
            for (int j = 0; j < kichThuoc; j++) {
                cout << bang[i][j] << "  ";
            }
            cout << endl;
        }
    }

    // Chon ky hieu cho hai nguoi choi
    void datKyHieu(char kyHieu1, char kyHieu2) {
        kyHieuNguoiChoi1 = kyHieu1;
        kyHieuNguoiChoi2 = kyHieu2;
        nguoiChoiHienTai = kyHieuNguoiChoi1; // Nguoi choi 1 bat dau truoc
    }

    // Chon ky hieu cho nguoi choi va may tinh
    void datKyHieuMay(char kyHieu) {
        kyHieuNguoiChoi1 = kyHieu;
        kyHieuNguoiChoi2 = (kyHieu == 'X') ? 'O' : 'X';
        nguoiChoiHienTai = kyHieuNguoiChoi1; // Nguoi choi bat dau truoc
    }

    // Kiem tra dieu kien thang
    bool kiemTraThang() {
        int soLienTiep = (kichThuoc <= 5) ? 3 : 5;  // So ky hieu can de thang

        // Kiem tra cac hang
        for (int i = 0; i < kichThuoc; i++) {
            int dem = 0;
            for (int j = 0; j < kichThuoc; j++) {
                if (bang[i][j] == nguoiChoiHienTai) {
                    dem++;
                    if (dem == soLienTiep) return true;
                } else {
                    dem = 0;
                }
            }
        }

        // Kiem tra cac cot
        for (int j = 0; j < kichThuoc; j++) {
            int dem = 0;
            for (int i = 0; i < kichThuoc; i++) {
                if (bang[i][j] == nguoiChoiHienTai) {
                    dem++;
                    if (dem == soLienTiep) return true;
                } else {
                    dem = 0;
                }
            }
        }

        // Kiem tra duong cheo chinh (tu tren trai xuong duoi phai)
        for (int i = 0; i <= kichThuoc - soLienTiep; i++) {
            for (int j = 0; j <= kichThuoc - soLienTiep; j++) {
                int dem = 0;
                for (int k = 0; k < soLienTiep; k++) {
                    if (bang[i+k][j+k] == nguoiChoiHienTai) {
                        dem++;
                        if (dem == soLienTiep) return true;
                    } else {
                        break;
                    }
                }
            }
        }

        // Kiem tra duong cheo phu (tu tren phai xuong duoi trai)
        for (int i = 0; i <= kichThuoc - soLienTiep; i++) {
            for (int j = soLienTiep - 1; j < kichThuoc; j++) {
                int dem = 0;
                for (int k = 0; k < soLienTiep; k++) {
                    if (bang[i+k][j-k] == nguoiChoiHienTai) {
                        dem++;
                        if (dem == soLienTiep) return true;
                    } else {
                        break;
                    }
                }
            }
        }

        return false;
    }

    // Kiem tra bang co con cho trong khong
    bool kiemTraDayBang() {
        for (int i = 0; i < kichThuoc; i++) {
            for (int j = 0; j < kichThuoc; j++) {
                if (bang[i][j] == '-') return false;
            }
        }
        return true;
    }

    // Dat ky hieu tai vi tri
    bool datNuocDi(int hang, int cot) {
        if (hang < 0 || hang >= kichThuoc || cot < 0 || cot >= kichThuoc || bang[hang][cot] != '-') {
            return false;  // Nuoc di khong hop le
        }
        bang[hang][cot] = nguoiChoiHienTai;
        return true;
    }

    // Chuyen doi nguoi choi
    void doiNguoiChoi() {
        nguoiChoiHienTai = (nguoiChoiHienTai == kyHieuNguoiChoi1) ? kyHieuNguoiChoi2 : kyHieuNguoiChoi1;
    }

    // Choi voi may
    void choiVoiMay() {
        int hang, cot;
        while (true) {
            hienThiBang();
            if (nguoiChoiHienTai == kyHieuNguoiChoi1) {
                // Nguoi choi danh
                cout << "  Luot cua nguoi choi " << nguoiChoiHienTai << ". Nhap hang va cot (vi du: 1 1): ";
                cin >> hang >> cot;
                hang--; cot--; // Dieu chinh vi tri nguoi choi nhap theo dinh dang 1-based
                if (!datNuocDi(hang, cot)) {
                    cout << "  Nuoc di khong hop le! Thu lai." << endl;
                    continue;
                }
            } else {
                // May tinh danh
                cout << "  May tinh dang danh..." << endl;
                do {
                    hang = rand() % kichThuoc;
                    cot = rand() % kichThuoc;
                } while (!datNuocDi(hang, cot));
            }

            if (kiemTraThang()) {
                hienThiBang();
                cout << "  Nguoi choi " << nguoiChoiHienTai << " thang!" << endl;
                break;
            }
            if (kiemTraDayBang()) {
                hienThiBang();
                cout << "  Tran dau hoa!" << endl;
                break;
            }
            doiNguoiChoi();
        }
    }

    // Che do choi hai nguoi
    void choiHaiNguoi() {
        int hang, cot;
        while (true) {
            hienThiBang();
            cout << "  Luot cua nguoi choi " << nguoiChoiHienTai << ". Nhap hang va cot (vi du: 1 1): ";
            cin >> hang >> cot; 
            hang--; cot--; // Dieu chinh vi tri nguoi choi nhap theo dinh dang 1-based
            if (!datNuocDi(hang, cot)) {
                cout << "  Nuoc di khong hop le! Thu lai." << endl;
                continue;
            }

            if (kiemTraThang()) {
                hienThiBang();
                cout << "  Nguoi choi " << nguoiChoiHienTai << " thang!" << endl;
                break;
            }
            if (kiemTraDayBang()) {
                hienThiBang();
                cout << "  Tran dau hoa!" << endl;
                break;
            }
            doiNguoiChoi();
        }
    }
};

int main() {
    int kichThuoc;
    
    do {
        cout << "  Nhap kich thuoc bang (>= 3): ";
        cin >> kichThuoc;
        if (kichThuoc < 3) {
            cout << "  Kich thuoc bang phai lon hon hoac bang 3. Vui long nhap lai." << endl;
        }
    } while (kichThuoc < 3);
    
    TroChoiCaro game(kichThuoc);
    
    char cheDo;
    cout << "  Chon che do choi (1: Hai nguoi, 2: Choi voi may): ";
    cin >> cheDo;

    if (cheDo == '1') {
        char kyHieu1, kyHieu2;
        cout << "  Nguoi choi 1, chon ky hieu cua ban: ";
        cin >> kyHieu1;
        cout << "  Nguoi choi 2, chon ky hieu cua ban: ";
        cin >> kyHieu2;
        game.datKyHieu(kyHieu1, kyHieu2);
        game.choiHaiNguoi();
    } else if (cheDo == '2') {
        char kyHieuNguoiChoi;
        cout << "  Chon ky hieu cua ban (X hoac O): ";
        cin >> kyHieuNguoiChoi;
        game.datKyHieuMay(kyHieuNguoiChoi);
        game.choiVoiMay();
    } else {
        cout << "  Che do khong hop le!" << endl;
    }

    return 0;
}

