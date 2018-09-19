```Python

class ProbData(pd.Series):
    def __init__(self, data=None, dtype='float64', name=None):
        s = pd.Series(data, dtype=dtype)
        s = s.sort_values()
        _mean, _std = s.mean(), s.std()
        n = len(s)
        ppf = stats.norm.ppf([(i+0.5)/n for i in range(n)])
        super().__init__(ppf, s.values, dtype=dtype, name=name)
        self._mean = _mean
        self._std = _std

        
class ProbPlotData():
    def __init__(self, data=None, index=None, dtype='float64', 
                 name=None, copy=False, fastpath=False, *args, **kwargs):
        if isinstance(data, dict):
            self.data = [ProbData(item, dtype=dtype, name=key) for key, item in data.items()]
        else:
            self.data = [ProbData(data, dtype=dtype, name=name)]

        self.sigmaLevel = 6
        self.set_spec(np.nan, np.nan)
        
    @property
    def sigmaLevel(self):
        return self._sigmaLevel

    @sigmaLevel.setter
    def sigmaLevel(self, n):
        self._sigmaLevel = n

    def set_spec(self, a, b, color='red', linewidth=1):
        spec_max = spec_min = np.nan
        self.specLineColor = color
        self.specLineWidth = linewidth

        if isinstance(b, str):
            return
        elif isinstance(a, str):
            if a in '≦<＜':
                spec_max = b
            elif a  in '≧>＞':
                spec_min = b
            elif a in '＝=':
                spec_min = b
                spec_max = b
        else:
            spec_min = a
            spec_max = b

        self.spec_min = pd.Series(
            [-self.sigmaLevel-1, self.sigmaLevel+1],
            [spec_min, spec_min])

        self.spec_max = pd.Series(
            [-self.sigmaLevel-1, self.sigmaLevel+1],
            [spec_max, spec_max])

    def probplot(self, ax, style='.', color='blue', linewidth=0.5, 
                 fontsize=14, *args, **kwargs):

        yrange = self.sigmaLevel * np.array([-1, 1])
        for s in self.data:
            s.plot(style=style, color=color, ax=ax, *args, **kwargs)
            xrange = s._mean + s._std * yrange
            fittedLine = pd.Series(yrange, xrange)
            fittedLine.plot(color=color, ax=ax, linewidth=0.5)

        ymin, ymax = ax.get_ylim()
#         _ymin, _ymax = min(int(round(ymin)), -self.sigmaLevel), max(int(round(ymax)), self.sigmaLevel)

        self.spec_min.plot(color=self.specLineColor, linewidth=self.specLineWidth, ax=ax)
        self.spec_max.plot(color=self.specLineColor, linewidth=self.specLineWidth, ax=ax)

        xmin, xmax = ax.get_xlim()

        ax.tick_params(labelbottom=False)
        ax.tick_params(labelleft=False)
        ax.tick_params(which='both', width=0)

        _dy = stats.norm.cdf(range(-ymin, ymax+1))
        dy=stats.norm.ppf(_dy, loc=0, scale=1)

        ax.hlines(dy, xmin, xmax, color='grey', linewidth=0.5)
        ax.vlines(ax.get_xticks(), ymin, ymax, color='grey', linewidth=0.5)

        ax.set_xlim([xmin, xmax])
        ax.set_ylim([ymin, ymax])

        for i in ax.get_xticks()[1:-1]:
            plt.text(float(i), ymin-0.1, f'{round(i, 10)}', 
                     ha = 'center', va = 'top', fontsize=fontsize)

        for i, v in enumerate(dy):
            plt.text(xmin-0.01, dy[i], f'{round(v, 10):.0f}σ = {_dy[i]:.6%}', 
                     ha = 'right', va = 'center', fontsize=fontsize)

        return ax


items = ['A', 'B', 'C']
raw_datas = {s: [np.random.normal(40, 0.2) for i in range(10000)] for s in items}

probPlotDatas = ProbPlotData(raw_datas)

fig = plt.figure(figsize=(12, 9))
ax = fig.add_subplot(1,1,1)

probPlotDatas.set_spec('>', 39)
probPlotDatas.probplot(ax=ax)

```