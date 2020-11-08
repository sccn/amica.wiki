`clear x h b;`
`x = -10:0.01:10;`
`mu=[-2 0 2];`
`beta= [1 1 1]; sbeta = sqrt(beta);`
`rho=[1 2 10];`
`alpha = [0.5 0.2 0.3];`
`p = zeros(size(x));`
`for j = 1:length(mu)`
`    d(j,:) = alpha(j) * exp(-abs(sbeta(j)*(x-mu(j))).^rho(j)) * sbeta(j) / (2*gamma(1+1/rho(j)));`
`    p = p + d(j,:);`
`end`
`figure, hold on; set(gca,'fontsize',14);`
`plot(x,d','g');`
`plot(x,p,'linewidth',2);`
`set(gca,'XTick',-10:10); xlim([-8 6]); ylim([0 0.3]);`
`xlabel('\itx');ylabel('\itp_M(x)');    `

`N = 100000;`
`clear x h b;`
`figure, hold on;set(gca,'fontsize',14);`
`mu=[-2 0 2];`
`beta= [1 1 1]; sbeta = sqrt(beta);`
`rho=[1 2 10];`
`alpha = [0.5 0.2 0.3];  `
`for k = 1:length(mu)`
`    x(k,:) = gg6(1,N,mu(k),beta(k),rho(k));`
`end`
`nrnd = ceil(10*rand(1,N));`
`ind = 1 * (nrnd <= 5) + 2 * (nrnd > 5).*(nrnd <= 7) + 3 * (nrnd > 7);  `
`[h,b] = hist([x(1,ind==1) x(2,ind==2) x(3,ind==3)],150);`
`delt = b(2)-b(1);`
`bar(b,h/(N*delt),'b');`
`set(gca,'XTick',-10:10); xlim([-8 6]); ylim([0 0.3]);`
`xlabel('\itx \rm(bin)'); ylabel('normalized histogram');`