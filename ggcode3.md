`clear x h b;`
`figure, hold on;`
`mu = [-3 -1 2];`
`beta = [1 5 2];`
`rho = [1 2 10];`
`delt = 0.15;`
`cents = -12:delt:12;`
`for k = 1:length(mu)`
`    x(k,:) = gg6(1,100000,mu(k),beta(k),rho(k));`
`    h(k,:) = histc(x(k,:),cents);`
`end`
`bar(cents,h(1,:)/(100000*delt),'b');`
`bar(cents,h(2,:)/(100000*delt),'g');`
`bar(cents,h(3,:)/(100000*delt),'r');`
`xlim([-8 8]); set(gca,'XTick',-10:10);`
`set(gca,'fontsize',14);`
`xlabel('\itx \rm(bin)'); ylabel('normalized histogram');`