# Welcome to the DECIMER_Web wiki!

Deep Learning for Chemical Image Recognition (DECIMER) is a step towards automated chemical image segmentation and recognition. DECIMER is actively developed and maintained by the [Steinbeck group](https://cheminf.uni-jena.de/) at the [Friedrich Schiller University Jena](https://www.uni-jena.de/).

## How to run DECIMER_Web locally
```shell
git clone https://github.com/OBrink/DECIMER_Web.git
sudo chmod -R 777 DECIMER_Web
cd DECIMER_Web/
mv .env.example .env
sed -i '$ d' routes/web.php (Which deletes the last line "URL::forceScheme('https');")
sudo chmod -R 777 storage/
sudo chmod -R 777 bootstrap/cache/
docker-compose up --build -d
```
- Open your browser (DECIMER works best on Chrome and Chromium-based web browsers) and enter http://localhost:80
- On the first run, you will be asked to generate an app key for the Laravel app
- Click on "Generate app key"
- Refresh the webpage. Now, DECIMER_Web is running locally on your machine. Have fun!

## How to scale down the hardware requirements when running DECIMER_Web locally
When the Docker container is launched, it consumes approximately 20 GB of RAM. This is due to multiple instances of the deep learning models constantly being loaded into memory. When a user uploads a file, the models don't need to be loaded first and the user gets the results much quicker. When multiple people access decimer.ai simultaneously, the workload can be distributed over multiple instances and the app does not slow down. 

The above-mentioned multiple pre-loaded model instances are implemented using Python's socket module. Each model instance is handled by a socket server. When the web application processes a file, it sends a request to one of the available socket servers which then processes the given input data with the preloaded model and sends back the result.

By default, the following amount of socket servers with preloaded models is launched:
- 5 servers with the preloaded DECIMER V2 OCSR model 
- 8 servers with the preloaded DECIMER Segmentation model
- 4 servers with the preloaded STOUT V2 model

For the container that runs on decimer.ai, this makes sense to enable a good user experience and fast processing times when multiple people access decimer.ai at the same time. For someone who runs it locally, this may not make sense at all.

TODO

## How to remove the limitation of 10 pages and 20 structures when running DECIMER Web locally
TODO

# DECIMER.AI is powered by
[<img src="https://raw.githubusercontent.com/OBrink/DECIMER_Web/main/logos/DECIMER_Segmentation_logo.png" alt="drawing" width="250"/>](https://github.com/Kohulan/DECIMER-Image-Segmentation)
[<img src="https://raw.githubusercontent.com/OBrink/DECIMER_Web/main/logos//STOUT_logo.png" alt="drawing" width="250"/>](https://github.com/Kohulan/Smiles-TO-iUpac-Translator)
[<img src="https://raw.githubusercontent.com/OBrink/DECIMER_Web/main/logos//DECIMER_Transformer_logo.png" alt="drawing" width="250"/>](https://github.com/Kohulan/DECIMER-Image_Transformer)

## License:
- This project is licensed under the MIT License - see the [LICENSE](https://raw.githubusercontent.com/Kohulan/DECIMER-Image_Transformer/master/LICENSE?token=AHKLIF3EULMCUKCFUHIPBMDARSMDO) file for details

## Citation

- DECIMER: towards deep learning for chemical image recognition: Rajan, K., Zielesny, A., Steinbeck, C. J Cheminform, 12, 65 (2020).
- DECIMER-Segmentation: Automated extraction of chemical structure depictions from scientific literature: Rajan, K., Brinkhaus, H.O., Sorokina, M. et al. J Cheminform, 13, 20 (2021).
- DECIMER 1.0: deep learning for chemical image recognition using transformers: Rajan, K., Zielesny, A., Steinbeck, C. J Cheminform, 13, 61 (2021).
- STOUT: SMILES to IUPAC names using neural machine translation: Rajan, K., Zielesny, A., Steinbeck, C. J Cheminform, 13, 34 (2021).
