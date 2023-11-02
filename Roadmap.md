## Introduzione

[Modello di riferimento](https://keras.io/examples/vision/autoencoder/)

[Guida di riferimento](https://blog.keras.io/building-autoencoders-in-keras.html)

Nella guida vengono proposte diverse implementazioni di un sistema di image denoising basato su autoencoders.
L’ultima implementazione è particolarmente interessante perché fa uso del
concetto di Variational Autoencoder (VAE), visto nell’ultima lezione del corso.
In questo caso l’idea è la seguente:
- input → latent space → reconstructed output(dalla guida)
- an end-to-end autoencoder mapping inputs to reconstructions
- an encoder mapping inputs to the latent space
- a generator that can take points on the latent space and will output the corresponding reconstructed samples

La proposta di @FedericoCalandra è:
1. Addestriamo il modello “semplice” con il dataset MNIST. Analizziamo i risultati
(potremmo valutare l’andamento della loss function in funzione della quantità di rumore
introdotta)
2. Addestriamo il modello VAE sempre con MNIST. Confrontiamo i risultati con il
precedente
3. Ripetiamo i punti 1 e 2 con il dataset CIFAR10
4. Importiamo il dataset Smartphone Image Denoising Dataset (SIDD)
5. Valutiamo le performance dei due modelli con il nuovo dataset (probabilmente saranno pessime)
6. Implementiamo e testiamo il modello [CBDNet](https://github.com/GuoShi28/CBDNet)
7. Implementiamo e testiamo il modello [NBNet](https://github.com/MegEngine/NBNet)
8. Confrontiamo i risultati

CBDNet è un modello del 2018 (fa uso di CNNs)
NBNet è stato presentato nel 2021 e rappresenta lo stato dell'arte nell'ambito dell'image denoising (fa uso di SSA, non-local subspace attention module)

Utile: [State-of-the-art models](https://paperswithcode.com/sota/image-denoising-on-sidd)

## La letteratura scientifica

[Brief review of image denoising techniques](https://vciba.springeropen.com/articles/10.1186/s42492-019-0016-7#:~:text=Therefore%2C%20image%20denoising%20plays%20an,to%20restore%20the%20true%20image.)

Espone varie tecniche utilizzate per l’image denoising.
Note: potrebbe essere utile per dare un contesto per la presentazione del progetto.

[Image Denoising using Deep Learning: Convolutional Neural Network](https://ieeexplore.ieee.org/document/9057895)

Vengono comparate diverse tecniche “classiche” di image denoising (filtro di Wiener, filtro
bilaterale, ecc.) con un approccio basato su una rete CNN feed-forward.
Note: interessante la comparazione con metodi classici e come vengono presentati i risultati
(istogramma dei valori dei pixels).

[Image Denoising using Deep Learning](https://medium.com/analytics-vidhya/image-denoising-using-deep-learning-dc2b19a3fd54)

Articolo molto utile in cui vengono presentati e confrontati tre recenti modelli (più complessi) di
image denoising.

Note: l’autore usa due dataset
([uno](https://www.eecs.yorku.ca/~kamel/sidd/dataset.php), [due](https://adrianbarburesearch.blogspot.com/p/renoir-dataset.html))
che contengono coppie di immagini “pulite” e affette da rumore reale (non sintetico).
Viene introdotto il modello CBDNet (che potremmo implementare).

Vengono presentate due metriche di performance:
- Peak Signal to Noise Ratio (PSNR): [overview](https://www.ni.com/en/shop/data-acquisition-and-control/add-ons-for-data-acquisition-and-control/what-is-vision-development-module/peak-signal-to-noise-ratio-as-an-image-quality-metric.html)
- Structural Similarity Index (SSIM): [articolo originale](https://ieeexplore.ieee.org/document/1284395), [wikipedia](https://en.wikipedia.org/wiki/Structural_similarity)

Potremmo pensare di usare il [SSIM come loss function](https://stackoverflow.com/questions/57357146/use-ssim-loss-function-with-keras) per addestrare il nostro modello

[Toward Convolutional Blind Denoising of Real Photographs](https://arxiv.org/pdf/1807.04686v2.pdf)

Paper originale in cui viene presentato il modello CBDNet.
Note: se usiamo un dataset con immagini con rumore reale non serve implementare la Noise
Estimation Subnetwork.