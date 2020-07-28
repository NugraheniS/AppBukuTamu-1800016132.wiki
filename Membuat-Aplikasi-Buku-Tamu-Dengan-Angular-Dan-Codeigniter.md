# Membuat front end dengan angular #
Untuk membuat front end terlebih dahulu buat beberapa component pada angular lalu buat tampilannya.

## 1. Membuat component login dan user ##
Yang pertama buat project baru Angular dengan menggunakan command line (cmd)/ terminal dengan perintah berikut:
```
ng new buku-tamu
```
![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.1.jpg)

kemudian masuk kedalam folder project tersebut lalu ketikkan perintah berikut :
```
ng generate component login
```
dan
```
ng generate component user
```

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.3.jpg)


## 2. Menginstall material desain ##
Selanjutnya membuat tampilan untuk aplkasi dimana material dapat menggunakan desain dari google. Lakukan instalasi material terlebih dahulu dengan perintah seperti ini :
```
ng add @angular/material
```

Setelah itu buat folder material pada folder app kemudian buat file baru pada folder *material* dengan nama `material.ts`. Selanjutnya masukan komponen seperti berikut :
```
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatRadioModule } from '@angular/material/radio';
import { MatSelectModule } from '@angular/material/select';
import { MatSliderModule } from '@angular/material/slider';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatMenuModule } from '@angular/material/menu';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatListModule } from '@angular/material/list';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatCardModule } from '@angular/material/card';
import { MatStepperModule } from '@angular/material/stepper';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatDialogModule } from '@angular/material/dialog';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';

export const MaterialDesign = [
   MatCheckboxModule,
   MatCheckboxModule,
   MatButtonModule,
   MatInputModule,
   MatAutocompleteModule,
   MatDatepickerModule,
   MatFormFieldModule,
   MatRadioModule,
   MatSelectModule,
   MatSliderModule,
   MatSlideToggleModule,
   MatMenuModule,
   MatSidenavModule,
   MatToolbarModule,
   MatListModule,
   MatGridListModule,
   MatCardModule,
   MatStepperModule,
   MatTabsModule,
   MatExpansionModule,
   MatButtonToggleModule,
   MatChipsModule,
   MatIconModule,
   MatProgressSpinnerModule,
   MatProgressBarModule,
   MatDialogModule,
   MatTooltipModule,
   MatSnackBarModule,
   MatTableModule,
   MatSortModule,
   MatPaginatorModule
]
```

Kemudian buka `app.module.ts` dan tambahkan module material seperti ini :
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';

import { MaterialDesign } from './material/material';
import { LoginComponent } from './login/login.component';
import { UserComponent } from './user/user.component';


@NgModule({
  declarations: [
    AppComponent,
    LoginComponent,
    UserComponent,
    TambahDataComponent
  ],

  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign, 
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## 3. Mengatur routing ##
Selanjutnya mengatur routingnya dengan membuka `app-routing.module.ts` kemudian tambahkan *import LoginComponent* dan *UserComponent*. Lalu tambahkan juga objek routenya.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.4.jpg)

## 4. Membuat tampilan halaman utama ##
Langkah pertama buka `app.component.html` kemudian buat kodenya seperti ini :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.5.jpg)

Kemudian buka `login.component.html` untuk membuat tampilan form login, buat kodenya seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.6.jpg)

Lalu tambahkan juga kode css pada `login.component.css` seperti ini :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.7.jpg)

Tambahkan juga *form module* pada `app.module.ts`
```
..
import { FormsModule } from '@angular/forms'
..
..
imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
    FormsModule
  ],
..
..
```

Setelah itu buka `login.component.ts` untuk menambahkan data dan fungsi untuk login ke user. tambahkan kodenya seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.8.jpg)

Selanjutnya membuat tampilan halaman user dengan membuka `user.component.html` lalu tambahkan kode htmlnya seperti berikut.
```
<div class="container">
    <button class="btn-tambah" mat-raised-button color="primary" (click)="buatData()">Add Data</button>
    <mat-card>
      <mat-card-header>
        <mat-card-title>Daftar Tamu</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <mat-list>
          <mat-list-item>
            <img matListAvatar src="assets/avatar.jpg" alt="...">
            <h3 matLine> Upin </h3>
            <p matLine>
              <span> Upin@gmail.com </span>
            </p>
            <p matLine>
              <span>Jl. Kaliurang Km 10, Yogyakarta</span>
            </p>
            <button class="btn-edit" mat-raised-button color="accent">Edit</button>
            <button class="btn-selesai" mat-raised-button color="warn">Done</button>
          </mat-list-item>
          <mat-list-item>
            <img matListAvatar src="assets/avatar1.jpeg" alt="...">
            <h3 matLine> Ipin</h3>
            <p matLine>
              <span> Ipin@gmail.com </span>
            </p>
            <p matLine>
              <span>Jl. Magelang Km 16, Yogyakarta</span>
            </p>
            <button mat-icon-button [matMenuTriggerFor]="menu">
              <mat-icon>more_vert</mat-icon>
            </button>
            <mat-menu #menu="matMenu">
              <button mat-menu-item>Detail</button>
              <button mat-menu-item>Edit</button>
              <button mat-menu-item>Delete</button>
            </mat-menu>          
      </mat-list-item>
    </mat-list>
   </mat-card-content>
  </mat-card>
  </div>
```
Tambahkan juga css pada `user.component.css`
```
.container {
    padding: 50px 100px 50px 100px;
    background-color: gainsboro;
  }
  
  .btn-tambah {
    margin-bottom: 20px;
  }
  
  .btn-edit {
    margin-right: 10px;
  }
```

Sehingga tampilan pertamanya akan menjadi seperti ini :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/5.jpg)

## 5. Dialog tambah data ##

Selanjutnya membuat dialog untuk menambahkan data yang mana disini menggunakan komponen dialog dari material desain.

Pertama buat komponen baru untuk tambah data dengan perintah berikut. 
```
ng g c tambah-data
```
![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/0.9.jpg)

Setelah itu buka `tambah-data.component.html`, kemudian tambahkan kode berikut untuk mengatur tampilannya.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.2.jpg)

Lalu untuk menampilkan dialog buka `app.module.ts` kemudian tambahkan `entryComponents` berikut.
```
entryComponents: [
    TambahDataComponent
  ]
```

Selanjutnya buka `user.component.ts` dan tambahkan kode seperti ini.

```
...
...
import { DetailDataComponent } from './detail-data/detail-data.component';

@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})
export class UserComponent implements OnInit {

  constructor(
    public dialog: MatDialog,
    ) { }

  ngOnInit(): void {
  }
  buatData() {
    const dialogRef = this.dialog.open(TambahDataComponent, {
      width: '450px',
    });
    dialogRef.afterClosed().subscribe(result => {
      console.log('Dialog ditutup');
    });
  }
  
}
```

Pada fungsi `buatData()` berfungsi untuk menampilkan dialog `tambah-data` yang sebelumnya telah dibuat, sehingga tampilannya menjadi seperti ini.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.4.jpg)

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.5.jpg)

## 6. Dialog detail data ##
Selanjutnya membuat dialog untuk melihat detail data.

Pertama buat komponen baru untuk detail data dengan perintah berikut. 
```
ng g c detail-data
```
![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.jpg)

Setelah itu buka `detail-data.component.html`, kemudian tambahkan kode berikut untuk mengatur tampilannya.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.1.jpg)

Lalu untuk menampilkan dialog buka `app.module.ts` kemudian tambahkan `entryComponents` berikut.
```
entryComponents: [
    ...
    DetailDataComponent
  ]
```

Selanjutnya buka `user.component.ts` dan tambahkan kode seperti ini.

```
...
...
import { DetailDataComponent } from '../detail-data/detail-data.component';
...
...
detailData()
	  {
	    const dialogRef = this.dialog.open(DetailDataComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }
...
```
Selanjutnya panggil fungsi detailData() melalui tombol DETAIL pada list menu `user.component.html`, dengan menambahkan (click)="detailData()".

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.3.jpg)

Sehingga hasilnya seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.2.jpg)

## 7. Membuat Dialog Konfirmasi Hapus Data ##
Selanjutnya membuat dialog konfirmasi yang digunakan ketika akan menghapus data yang berfungsi untuk memastikan bahwa apakah benar-benar akan menghapus data. Berikut langkah membuat dialog konfirmasinya :

Langkah pertama buat komponen dialog-konfirmasi menggunakan perintah seperti berikut :
```
ng g c dialog-konfirmasi
```
Kemudian tambahkan `DialogKonfirmasiComponent` pada atribut `entryComponents` dalam file `app.module.ts.` Lalu Import komponen `DialogKonfirmasiComponent` pada `user.component.ts` dan tambahkan fungsi untuk menampilkan dialog.
```
...
 import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-konfirmasi.component';
 .
 .
 ...
 konfirmasiHapus()
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
			}
		});
 }
 ...
```
Lalu tambahkan kode HTML pada file `dialog-konfirmasi.html`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.4.jpg)

Setelah itu tambahkan fungsi `konfirmasi()` pada `dialog-konfirmasi.ts`
```
...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
```
Sehingga hasilnya seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.5.jpg)

# Membuat back end dengan codeigniter #

## 1. Menginstall codeigniter  ##

Sebelumnya download terlebih dahulu coigniter https://codeigniter.com/download
Lalu extract lalu pindahkan pada folder `htdocs` pada XAMPP dan ubah nama foldernya menjadi *rest-api*.

Kemudian buka project tersebut dengan kode editor. Untuk menjalankan project codeigniter.

### Menyediakan Data pada API ###
Pertama yaitu membuat Mysql database. Buat database baru dengan nama `bukutamu` dengan struktur data seperti berikut.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.5a.jpg)

Selanjutnya menyediakan Data pada API Codeigniter, agar API yang dibuat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada app/config/database.php lalu isikan nama pada atribut database sesuai dengan nama database yang telah dibuat.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.6.jpg)


Ubah pada file `env` menjadi `.env` kemudian ubah `CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.7.jpg)


Masih pada file `.env` uncomment dan sesuaikan menjadi seperti ini.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.8.jpg)

Pada fungsi `getUser` digunakan untuk mengambil data di dalam tabel.

### Membuat Model ###
Setelah itu buat file baru pada folder `Models` lalu beri nama menjadi `Muser.php` dan tambahkan kodenya seperti ini.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/1.9.jpg)

### Membuat controller ###
Kemudian buat file pada folder `Controllers` dan beri nama `User.php` sebagai controllernya. Lalu sesuaikan kodenya menjadi seperti ini.
```
<?php

namespace App\Controllers;

use App\Models\Muser;
use CodeIgniter\RESTful\ResourceController;

class User extends ResourceController
{
   protected $format = 'json';
   protected $modelName = 'use App\Models\Muser';

   public function __construct()
   {
      $this->muser = new Muser();
   }

   public function index()
   {
      $muser  = $this->muser->getUser();

      foreach ($muser as $row) {
         $muser_all[] = [
            'id' => intval($row['id']),
            'nama' => $row['nama'],
            'email' => $row['email'],
            'alamat' => $row['alamat'],
            'kodepos' => $row['kodepos'],
         ];
      }

      return $this->respond($muser_all, 200);
   }
 }
```

`ResourceController` sebagai parent dari controller yang memuat berbagai macam fungsi seperti edit, delete, dll.

### Mengatur resources user ###
Selanjutnya buka file `Routes.php` kemudian tambahkan kode berikut dibawah `$routes->get('/', 'Home::index');`, seperti ini.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/2.1.jpg)

### Membuat fungsi tambah data ###
Buka file `Muser.php` dan tambahkan fungsi berikut.
```
...
...
public function insertUser($data)
   {
      $query = $this->db->table($this->table)->insert($data);
      if ($query) {
         return true;
      } else {
         return false;
      }
   }
```  

pada fungsi `insertData` berfungsi untuk menambah data ke dalam database.

Setelah itu buka controller `User.php` dan tambahkan fungsi create untuk memanggil fungsi yang ada pada model. Seperti berikut ini :
```
...
...
 public function create()
   {
      $nama = $this->request->getPost('nama');
      $email = $this->request->getPost('email');
      $alamat = $this->request->getPost('alamat');

      $data = [
         'nama' => $nama,
         'email' => $email,
         'alamat' => $alamat
      ];

      $simpan = $this->muser->insertUser($data);

      if ($simpan == true) {
         $output = [
            'status' => 200,
            'message' => 'Berhasil menyimpan data',
            'data' => ''
         ];
         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Gagal menyimpan data',
            'data' => ''
         ];
         return $this->respond($output, 400);
      }
   }
```
### Menambahkan fungsi tampil dan edit ###
Tambahkan kode pada controller `User.php` seperti berikut.
```
...
...

   public function show($id = null)
   {
      $muser = $this->muser->getUser($id);

      if (!empty($muser)) {
         $output = [
            'id' => intval($muser['id']),
            'nama' => $muser['nama'],
            'email' => $muser['email'],
            'kodepos' => $muser['kodepos'],
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Data tidak ditemukan',
            'data' => ''
         ];

         return $this->respond($output, 400);
      }
   }

   public function edit($id = null)
   {
      $muser = $this->muser->getUser($id);

      if (!empty($muser)) {
         $output = [
            'id' => intval($muser['id']),
            'nama' => $muser['nama'],
            'alamat' => $muser['alamat'],
            'kodepos' => $muser['kodepos'],
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => 400,
            'message' => 'Data tidak ditemukan',
            'data' => ''
         ];
         return $this->respond($output, 400);
      }
   }
```

### Menambah fungsi update ###
Buka file model `Muser.php` lalu tambahkan fungsi `updateUser` untuk melakukan update pada data.
```
...
...
public function updateUser($data, $id)
   {
      return $this->db->table($this->table)->update($data, ['id' => $id]);
   }
```

Setelah itu buka kembali file `User.php` dan tambahkan fungsi update seperti berikut.
```
...
public function update($id = null)
   {

      $data = $this->request->getRawInput();

  
      $muser = $this->muser->getUser($id);

      
      if (!empty($muser)) {
         
         $updateUser = $this->muser->updateUser($data, $id);

         $output = [
            'status' => true,
            'data' => '',
            'message' => 'sukses melakukan update'
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => false,
            'data' => '',
            'message' => 'gagal melakukan update'
         ];

         return $this->respond($output, 400);
      }
   }
```

### Menambahkan fungsi delete ###
Selanjutnya menambahkan fungsi untuk menghapus data dengan membuka `Muser.php` dan tambahkan fungsi deleteUser.
```
...
 public function deleteUser($id)
   {
      return $this->db->table($this->table)->delete(['id' => $id]);
   }
```
Lalu pada controller `User.php` tambahkan fungsi delete.
```
 public function delete($id = null)
   {

      $muser = $this->muser->getUser($id);

      
      if (!empty($muser)) {
         
         $deleteUser = $this->mtuser->deleteUser($id);

         $output = [
            'status' => true,
            'data' => '',
            'message' => 'sukses hapus data'
         ];

         return $this->respond($output, 200);
      } else {
         $output = [
            'status' => false,
            'data' => '',
            'message' => 'gagal hapus data'
         ];

         return $this->respond($output, 400);
      }
   }
```

Jika sudah lakukan testing melalui POSTMAN dengan menulisankan localhost:8080/user, maka hasilnya akan seperti ini.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/5.1.jpg)

## 2. Mengatur koneksi angular ##
Selanjutnya membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Berikut langkah untuk melakukan pengaturan koneksi pada angular :

Tambahkan module `http client` ke dalam `app.module.ts`.
```
...
...
import { HttpClientModule } from '@angular/common/http';
...

  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    FormsModule,
    MaterialDesign, 
    HttpClientModule,
...
```
Selanjutnya membuat `api service` dengan menjalankan perintah berikut ini melalui terminal.
```
ng g service api
```
![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/2.2.jpg)

Kemudian pada file `api.service.ts` tambahkan kodenya menjadi seperti ini.
```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class ApiService {
  constructor() { }
}
```
Selanjutnya adalah membuat fungsi pada `api.service.ts`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/2.3.jpg)


`apiUrl` merupakan base url dari rest api untuk mengakses fungsi CRUDi.

Setelah itu buka file `user.component.ts` lalu tambahkan kodenya seperti ini.
```
...
...
import { ApiService } from '../api.service';


@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})
export class UserComponent implements OnInit {

  constructor(
    public dialog: MatDialog,
    public api: ApiService
    ) {this.getData() 
    }

    
  user: any = []
  getData() {
    this.api.baca().subscribe(res => {
      this.user = res
    })
  }
...
```
fungsi `getData()` berfungsi untuk mengambil data dari api ke aplikasi angular yang telah dibuat.

Sehingga hasilnya akan seperti ini. Dimana data sudah tampil sesuai dengan databasenya

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/5.2.jpg)

## 3. Menambahkan Data Baru ##
Selanjutnya mengatur button tambah data untuk menambah data baru ke dalam database. Berikut langkah menambahkan data baru :

Yang pertama buka `api.service.ts` lalu tambahkan fungsi `simpan(data)`
```
simpan(data)
  {
    return this.http.post(this.apiUrl,data);
  } 
```

Kemudian buka file `tambah-data.component.ts` lalu tambah kode berikut : 

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.6.jpg)

Setelah itu buka file `tambah-data.component.html` lalu sesuaikan kode seperti berikut :
```
<h3 mat-dialog-title>Add</h3>
<div mat-dialog-content>
  <mat-form-field style="width: 100%;">
    <mat-label>Nama</mat-label>
    <input matInput  [(ngModel)]="data.nama" >
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Email</mat-label>
    <input matInput [(ngModel)]="data.email">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Alamat</mat-label>
    <input matInput [(ngModel)]="data.alamat">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Kode Pos</mat-label>
    <input matInput [(ngModel)]="data.kodepos">
  </mat-form-field>
</div>
<mat-dialog-actions>
  <span class="spacer"></span>
  <button mat-button mat-dialog-close>Cancel</button>
  <button mat-raised-button color="primary" (click)="simpan(data)">Save</button>
</mat-dialog-actions>
```

Dimana menambahkan kode `[(ngModel)]` berfungsi untuk mengambil data input.

Tambahkan juga fungsi trigger `(click)="simpan(data)"` pada button save.

Kemudian buka app.module.ts dan tambahkan kode seperti berikut :
```
...
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
...
.
.
.
@NgModule({
  ...
  imports: [
    ...
    FormsModule,
    ...
  ],
  ...
})
export class AppModule { }
```

## 4. Menampilkan Data ##
Selanjutnya menampilkan detail data yang tersimpan dengan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya.

Yang pertama ubah trigger dengan menambahkan parameter `item` pada file `user.component.html`.
```
<button mat-menu-item (click)="detailData(item)">Detail</button>
```

Kemudian buka file `user.component.ts` lalu sesuaikan kodenya seperti berikut :

```
}
  detailData(item)
	  {
	    const dialogRef = this.dialog.open(DetailDataComponent, {
        width: '450px', 
        data:item      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
    }
```

Setelah itu buka `detail-data.component.ts` lalu sesuaikan kodenya menjadi seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.7.jpg)

Kemudian buka file `detail-data.component.html` lalu ubah kode menjadi seperti berikut :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.8.jpg)

Sehingga hasilnya seperti berikut ketika click tombol detail.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/3.9.jpg) 

## 5. Memperbarui Data ##
Selanjutnya memperbarui data menggunakan UI yang sama dengan tambah data. Dimana memodifikasi kode yang ada pada `tambah-data.component.ts`.

Yang pertama buka file `user.component.html` lalu pastikan trigger sudah terdapat fungsi `editData(item)`.
```
<button mat-menu-item (click)="editData(item)">Edit</button>
```
Kemudian buka `user.component.ts` lalu tambahkan fungsi `editData(data)`.

```
editData(data)
    {
      const dialogRef = this.dialog.open(TambahDataComponent, {
        width: '450px',
        data:data
      });
      dialogRef.afterClosed().subscribe(result => {
        this.getData();    
      });
    }
```
Setelah itu buka `tambah-data.component.ts` dan sesuaikan kodenya seperti berikut :

```
import { Component, OnInit, Inject } from '@angular/core';
import { MatDialogRef,  MAT_DIALOG_DATA} from '@angular/material/dialog';
import {ApiService} from '../api.service';

...
...
export class TambahDataComponent implements OnInit {

  constructor(public api:ApiService, public dialogRef:MatDialogRef<TambahDataComponent>,
    @Inject(MAT_DIALOG_DATA) public itemData:any) { 
      if(itemData != null)
      {
        this.data=itemData;
      }
   }
    
  data:any={};

  ngOnInit(): void {
  }
  simpan(data)
  {
    if(data.id == undefined)
    {
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      });
    }else{
      this.api.ubah(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }
}
```

Kemudian pada `api.service.ts` tambahkan fungsi `ubah(data)`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.1.jpg)

Variabel data akan diisi oleh data detail data jika nilai variabel `itemData` bernilai null. Maka melakukan modifikasi terhadap file `user.component.ts` untuk fungsi buatData() agar fungsi `simpan(data)` memiliki dua fungsi.

Lalu sesuaikan kode pada fungsi buatData() di `user.component.ts`.
```
buatData() {
    const dialogRef = this.dialog.open(TambahDataComponent, {
      width: '450px',
      data:null
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData();
    });
  }
```
Sehingga hasilnya bisa melakukan perubahan data dan menyimpan perubahan secara otomatis dimana data akan tersimpan sesuai dengan perubahan yang sudah dilakukan.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.2.jpg)

## 6. Menghapus Data ##
Selanjutnya menambahkan fungsi penghapusan data dengan memodifikasi fungsi `konfirmasiHapus(id)` yang ada pada `user.component.ts`, seperti berikut.
```
konfirmasiHapus(id)
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
        console.log('Menghapus data');
        this.api.hapus(id).subscribe(res=>{
          this.getData();
      })
			}
		});
 }
```
Lalu pada `api.service.ts` tambahan fungsi berikut `hapus(id)`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.3.jpg)

Setelah itu tambahkan parameter `item.id` pada fungsi `konfirmasiHapus` pada trigger button delete di `user.component.html`.

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.4.jpg)

Sehingga hasilnya seperti berikut ketika melakukan penghapusan sebuah data :

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.5.jpg)

![](https://github.com/NugraheniS/AppBukuTamu-1800016132/blob/master/bukutamu_dan_restapi/src/assets/Pictures/4.6.jpg)
