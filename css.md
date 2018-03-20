*{
	margin:0;
	padding: 0;
	box-sizing: border-box;
	text-decoration: none;
	list-style: none;
}

/*NAV*/

nav{
	line-height: 60px;
}

.nav-link a:hover{
	color: #24a9d1;
	transition: all 0.2s;
}

.navbar-brand img{
	height: 25px;
	margin-left: 10%;
}

@media (min-width: 576px){
	.navbar-brand img{
	height: 35px;
	margin-left: 10%;
	}
}

.nav-item{
	color: #24a9d1;
	margin-left: 100px;
	font-weight: bold;
	transition: all 0.2s;

}


.nav-item:hover{
	color: #0087f9;
	transition: all 0.2s;
}


/*HEADER*/

header.container-fluid.famille{
	height: 300px;
	background-image: url(../img/famillebkg.jpg);
	background-size: cover;
	background-repeat: no-repeat;
    background-position: center;
    padding-top: 50px;

}
@media (min-width: 576px){
	header.container-fluid.famille{
	height: 500px;
	}
}

div.container{
	text-align: center;
}

article.col-md-12{
	margin-top: 100px;
}

header.container-fluid h1{
	color: white;
	text-shadow: 2px 2px 2px rgba(0, 0, 0, 0.5);
	display: none;
}

@media (min-width: 576px){
	header.container-fluid h1{
	display: block;
	}
}

header.container-fluid h2.header {
	color: white;
	text-shadow: 1px 1px 1px rgba(0, 0, 0, 0.5);
	font-size: 19px;
	vertical-align: center;
	display: none;
}
@media (min-width: 576px){
	header.container-fluid h2.header{
	display: block;
	}
}


/*FORM*/

div.form-row{
	margin-top:-100px;
	
}

#inputachat{
	height: 50px;
}
.form-control{
	height: 50px;
	border-radius: 0px;
	border: 0px;
	box-shadow:0px 0px 5px rgba(0, 0, 0, 0.5); 
}

.btn.btn-primary.lg-4 {
	height: 50px;
	border-radius: 0px;
	border: 0px;
}

@media (min-width: 576px){
	div.form-row{
	margin-top:80px;
	}
}

/*PICTO*/

li a img.imgpicto{
	height: 60px;
	margin-top: 40px;
	transition: all 0.2s ease-out;
}

li a:hover img.imgpicto{
	height: 70px;
	margin-top: 30px;
	transition: all 0.2s ease-out;
}

li a {
	color: black;
	text-decoration: none;
}

li a:hover {
	color: black;
	text-decoration: none;
}

/*ANNONCES*/

.container-fluid.gris{
	background-color: rgba(241, 241, 241, 0.3);
	margin-top: 40px;
}

.container.titre{
	text-align: left;
}

h3{
	padding-top: 50px;
	padding-bottom: 30px;
	font-weight: lighter;
}

h3 span{
	color: #0087f9;
}



div.couple{
	height:380px;
	background-image: url(../img/couple.jpg);
	background-repeat: no-repeat;
    background-position: left top;
    display: none;
    


}

@media (min-width: 768px){
	div.couple{
	display: block;
	}
}

.annonces{
	text-align: left;
	font-weight: bolder;

}

.annonces h4{
	font-size: 30px;
	text-align: left;
	margin-top: 50px;

	
}

.annonces h4 span{
	color: #0087f9;
	font-size: 30px;
	text-align: left;
}

.annonces p{
	font-weight: lighter;
	font-size: 20px;
	text-align: left;
}

}


/*BOX*/

.row.boutons{
	text-align: center;

}


.annonces #boxacheter {
	background-color: #19416b;
	width: 160px;
	text-align: center;
	height: 130px;
	margin-top: 20px;
	margin-left: 20%;
	transition: all 0.2s ease-out;
}

.annonces #boxacheter:hover{
	background-color: #0087f9;
	transition: all 0.2s ease-out;
	
}


.annonces #boxacheter img{
	margin-top: 15%;
	height: 50px;
	text-align: center;
}

.annonces #boxacheter span{
	color: white;
	font-size: 20px;
}

.annonces #boxacheter a{
	text-decoration: none;
}

.annonces #boxlouer {
	background-color: #19416b;
	width: 160px;
	text-align: center;
	height: 130px;
	margin-top: 20px;
	margin-left: 5%;
	transition: all 0.2s ease-out;
}

.annonces #boxlouer:hover{
	background-color: #0087f9;
	transition: all 0.2s ease-out;
	
}

.annonces #boxlouer a{
	text-decoration: none;
}

.annonces #boxlouer img{
	margin-top: 15%;
	height: 50px;
	text-align: center;
}

.annonces #boxlouer span{
	color: white;
	font-size: 20px;

}

/*POURQUOI*/


#img-alerte{
	height:250px;
	background-image: url(../img/pourquoi1.jpg);
	background-repeat: no-repeat;
	background-size: cover;
	

}
@media (min-width: 768px){
	#img-alerte{
	height:250px;
	background-image: url(../img/pourquoi1.jpg);
	background-repeat: no-repeat;
	background-size: contain ;
	}
}

#img-estimer{
	height:250px;
	background-image: url(../img/pourquoi2.jpg);
	background-repeat: no-repeat;
	background-size: cover;
	

}
@media (min-width: 768px){
	#img-alerte{
	height:250px;
	background-image: url(../img/pourquoi2.jpg);
	background-repeat: no-repeat;
	background-size: contain ;
	}
}

#img-annuaire{
	height:250px;
	background-image: url(../img/pourquoi3.jpg);
	background-repeat: no-repeat;
	background-size: cover;
	

}
@media (min-width: 768px){
	#img-alerte{
	height:250px;
	background-image: url(../img/pourquoi3.jpg);
	background-repeat: no-repeat;
	background-size: contain ;
	}
}

#img-prix{
	height:250px;
	background-image: url(../img/pourquoi4.jpg);
	background-repeat: no-repeat;
	background-size: cover;
	

}
@media (min-width: 768px){
	#img-alerte{
	height:250px;
	background-image: url(../img/pourquoi4.jpg);
	background-repeat: no-repeat;
	background-size: contain ;
	}
}

.descrip{
	margin-top: 50px;
	margin-bottom: 50px;
	text-align: left;
	font-size: 14px;
	line-height: 14px;
}

/*FOOTER*/

.container-fluid.bleu{
	background-color: #222b37;
}

.theme-footer{
	margin-top:50px;
	line-height: 40px;
	color: #696e7e;
	text-align: left;
}
.item-footer{
	text-align: left;
}
.item-footer a{
	color: #ffffff;
	font-size: 15px;
}

.item-footer a:hover{
	color: #ffffff;
	font-size: 15px;
	text-decoration: underline;
}
.separateur{
	border-top: 2px solid #ffffff;
	margin-bottom: 20px;
	margin-top: 20px;
}

.footer-brand img{
	height: 40px;
	margin-top: 50px;
	margin-left: -30%;

	
}