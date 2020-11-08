`x = -6:0.01:6;`
`rho = [1 1.5 2 4 10];`
`p = [];`
`for k = 1:length(rho)`
`    p = [p exp(-abs(x').^rho(k)) / (2*gamma(1+1/rho(k)))];`
`end`
`figure, hold on; set(gca,'fontsize',14);`
`plot(x,p,'linewidth',2);`
`str = num2str(rho');`
`clear str2;`
`for k = 1:length(rho)`
`    str2(k,:) = ['\it\rho =' str(k,:)];`
`end`
`legend(str2); xlabel('\itx'); ylabel('\itGG(x\rm;\it\rho)'); xlim([-6 6])`