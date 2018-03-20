<!DOCTYPE html>
<html lang="fr">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
	<title>consortium test</title>

	<!-- css -->
	<link rel="stylesheet" href="css/bootstrap.min.css">
	<link rel="stylesheet" href="css/style.css">
</head>
<body>


<!-- NAV -->

	<nav class=" container navbar navbar-expand-lg navbar-light bg-white">
	  	<a class="navbar-brand" href="#"><img src="img/logo_lcm.png" alt=""></a>
	  	<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNavDropdown" aria-controls="navbarNavDropdown" aria-expanded="false" aria-label="Toggle navigation">
   		<span class="navbar-toggler-icon"></span>
		</button>
	  <div class="collapse navbar-collapse" id="navbarNavDropdown">
	    <ul class="navbar-nav">
	      <li class="nav-item dropdown">
	        <a class="nav-link dropdown-toggle" href="#" id="navbarDropdownMenuLink" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">Annonces</a>

	      </li>
	      <li class="nav-item">
	        <a class="nav-link" href="#">Actualité</a>
	      </li>
	      <li class="nav-item">
	        <a class="nav-link" href="#">Déposer une annonce</a>
	      </li>
	      <li class="nav-item">
	        <a class="nav-link" href="#">Contact</a>
	      </li>
	    </ul>
	  </div>
	</nav>

	<!-- END NAV -->

	<!-- HEADER -->

	<header class="container-fluid famille">
		<div class="container">
			<div class="row">
				<article class="col-md-12">
					<h1>Faites comme chez vous</h1>
					<h2 class="header">Immobilier à vendre et à louer</h2>
				</article>
			</div>
			<form>
			  <div class="form-row">
			    <div class="form-group col-md-3 col-sm-12 col-xs-12">
			      <select id="inputachat" class="form-control">
			        <option selected>Achat</option>
			        <option>...</option>
			      </select>
			    </div>
			    <div class="form-group col-md-3 col-sm-12 col-xs-12">
			      <select id="inputachat" class="form-control">
			        <option selected>Maison, Appartement</option>
			        <option>...</option>
			      </select>
			    </div>
			    <div class="col-md-auto col-sm-12 col-xs-12">
			      <input type="text" class="form-control" placeholder="Ville,code postal">
			    </div>
			    <div class="col-md-auto col-sm-12 col-xs-12">
			      <input type="text" class="form-control" placeholder="Prix max.">
			    </div>
			    <div class="col-md-auto col-sm-12 col-xs-12">
			      <button type="submit" class="btn btn-primary lg-4">RECHERCHER</button>
			    </div>
			  </div>
			</form>	
		</div>

	</header>

	<!-- END HEADER -->

	<!-- PICTO -->

	<div class="container-fluid">
		<div class="container">
			<div class="row">
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li><a href="#"><img class="imgpicto" src="img/acheter.svg" alt="1"></a></li>
						<li><a href="#">Acheter un bien</a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li><a href="#"><img class="imgpicto" src="img/louer.svg" alt="1"></a></li>
						<li><a href="#">Louer un bien </a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li><a href="#"><img class="imgpicto" src="img/vendre.svg" alt="1"></a></li>
						<li><a href="#">Vendre votre bien</a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li><a href="#"><img class="imgpicto" src="img/depot-annonce.svg" alt="1"></a></li>
						<li><a href="#">Déposer votre annonce</a></li>
					</ul>
				</article>
			</div>	
		</div>
	</div>

	<!-- END PICTO -->

	<!-- ANNONCES -->
	<div class="container-fluid gris">
		<div class="container titre">
			<article class="row col-md-5">
				<h3>Les dernières <span>annonces</span></h3>
			</article>
		</div>
	</div>
	<div class="container-fluid beige">
		<div class="container">
			<div class="couple">
				<div class="annonces">
					<div class="row">
						<div class="col-md-5"></div>
						<div class="col-md-7 col-md-offset-4">
							<h4>En quelques clics découvrez <span>des milliers d'annonces</span></h4>
							<p>Laissez-vous guider pas à pas dans une recherche par critères,
								ou optez pour une pré-sélection de villes.</p>
							<div class="row boutons">
								<div id="boxacheter">
									<a href=""><ul>
										<li><img src="img/acheter_prog.svg" alt="Acheter"></li>
										<li><span class="achat">ACHETER</span></li>
									</ul></a>
								</div>
								<div id="boxlouer">
									<a href=""><ul>
										<li><img src="img/louer_prog.svg" alt="Acheter"></li>
										<li><span class="achat">LOUER</span></li>
									</ul></a>
								</div>
							</div>
						</div>
						
					</div>
				</div>
			</div>
		</div>
	</div>
<!-- END ANNONCES -->

<!-- POURQUOI -->
	<div class="container-fluid">
		<div class="container titre">
			<article class="row col-md-5">
				<h3>Pourquoi choisir <span>Les Clés Du Midi</span></h3>
			</article>
			<!-- <div class="container">
				<div class="row list-choisir col-md-12">
					<div id="img-alerte" class="col-lg-3 col-md-3 col-sm-12 col-xs-12">
						<a href=""><ul>
							<li><h4>ALERTE </h4></li>
							<li><span class="item-pourquoi">EMAIL</span></li>
						</ul></a>
					</div>
					<div id="img-estimer" class="col-lg-3 col-md-3 col-sm-12 col-xs-12">
						<a href=""><ul>
							<li><h4>ESTIMER </h4></li>
							<li><span class="item-pourquoi">VOTRE BIEN</span></li>
						</ul></a>
					</div>
					<div id="img-annuaire" class="col-lg-3 col-md-3 col-sm-12 col-xs-12">
						<a href=""><ul>
							<li><h4>ANNUAIRE </h4></li>
							<li><span class="item-pourquoi">D'AGENCE</span></li>
						</ul></a>
					</div>
					<div id="img-prix" class="col-lg-3 col-md-3 col-sm-12 col-xs-12">
						<a href=""><ul>
							<li><h4>PRIX </h4></li>
							<li><span class="item-pourquoi">DE L'IMMOBILIER</span></li>
						</ul></a>
					</div>
				</div> -->
					<article class="row descrip">
						<p>Lesclesdumidi.com est <strong>un portail immobilier national</strong>  proposant différents services pour toutes personnes ayant <strong>un projet d'achat, de vente ou de location</strong>. Vous pourrez soit accéder à un listing d’annonces immobilières couvrant la plupart des villes françaises, soit effectuer une recherche ciblée par critères. <br><br>
						Nos annonces ciblent tous les types de biens, pour particuliers et professionnels : maisons, appartement, locaux commerciaux, villas de luxe, terrains ...<br><br>

						La consultation des annonces et abonnement aux <strong>alertes emails sont entièrement gratuites et sans engagement</strong>. Et si un bien immobilier retient votre attention, contacter tout simplement l'agence immobilière le proposant.<br><br>

						L'équipe éditoriale du portail Lesclesdumidi.com publie également chaque jour de nouveaux articles afin de vous apporter une information sur l'actualité immobilière nationale aussi complète qu'enrichissante. Au fil de nos pages, vous découvrirez de même de très nombreuses informations sur le <strong>marché immobilier et son évolution, ville par ville</strong> .<br><br>

						Bien plus qu'un site d'annonces, le portail Lesclesdumidi.com est un <strong>outil complet, puissant, simple et accessible à tous</strong>, pour que votre projet immobilier reste une belle aventure et une expérience unique.</p>
					</article>
			</div>
		</div>
	</div>

	<!-- FOOTER -->

	<div class="container-fluid bleu">
		<div class="container">
			<div class="row">
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li class="theme-footer">LE GUIDE</li>
						<li class="item-footer"><a href="#">Estimation immobilière</a></li>
						<li class="item-footer"><a href="#">Mandat de vente</a></li>
						<li class="item-footer"><a href="#">Mandat de recherche</a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li class="theme-footer">A CONSULTER</li>
						<li class="item-footer"><a href="#">Estimation immobilière</a></li>
						<li class="item-footer"><a href="#">Mandat de vente</a></li>
						<li class="item-footer"><a href="#">Mandat de recherche</a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li class="theme-footer">NOS SERVICES</li>
						<li class="item-footer"><a href="#">Estimation immobilière</a></li>
						<li class="item-footer"><a href="#">Mandat de vente</a></li>
						<li class="item-footer"><a href="#">Mandat de recherche</a></li>
					</ul>
				</article>
				<article class="col-lg-3 col-md-3 col-sm-6 col-xs-12">
					<ul>
						<li class="theme-footer">A PROPOS</li>
						<li class="item-footer"><a href="#">Estimation immobilière</a></li>
						<li class="item-footer"><a href="#">Mandat de vente</a></li>
						<li class="item-footer"><a href="#">Mandat de recherche</a></li>
					</ul>
				</article>
			</div>
			<div class="row">
				<div class="separateur"></div>
			</div>
			<div class="row">
				<article class="col-lg-4 col-md-4 col-sm-12 col-xs-12">
					<ul>
						<li class="footer-brand"><img src="img/logo_lcm.png" alt=""></li>
						<li class="item-footer"><a href="#">Copyright 2017 Les Clés Du Midi</a></li>
					</ul>
				</article>
				<article class="col-lg-2 col-md-2 col-sm-12 col-xs-12 ">
					<ul>
						<li class="theme-footer">LE GROUPE</li>
						<li class="item-footer"><a href="#">Consortium Immobilier</a></li>
						<li class="item-footer"><a href="#">Création Site Immo</a></li>
						<li class="item-footer"><a href="#">Excellentissimmo</a></li>
					</ul>
				</article>
			</div>	
		</div>
	</div>

</body>
</html>